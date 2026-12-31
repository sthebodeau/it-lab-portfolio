<sub><b>HOME LAB // GLPI ON ALMALINUX 10</b></sub>

# Building a GLPI Service Desk on AlmaLinux: Catalog, SSO, and Email-to-Ticket

**Steven Thebodeau**

<table>
<tr><th align="left">Date</th><td>June 29, 2026</td></tr>
<tr><th align="left">Environment</th><td>AlmaLinux 10, Apache (httpd), PHP 8.3, MariaDB, GLPI, Microsoft Entra ID (SAML), SMTP2GO</td></tr>
<tr><th align="left">Skills</th><td>Linux server administration, LAMP stack, SELinux, ITSM service catalog design, SAML SSO, email-to-ticket, SMTP relay troubleshooting</td></tr>
</table>

---

I stood up a working ITSM service desk on a self-managed AlmaLinux server: a real service catalog with per-category intake, single sign-on through Entra ID, email-to-ticket over IMAP, and outbound notifications through a relay after the host blocked direct SMTP.

## The goal

I wanted a ticketing platform built the way a real shop would run it, not a sandbox that only proves the app installs. The plan was GLPI on a self-managed AlmaLinux 10 box: a service catalog with per-category intake templates so tickets arrive with the information you actually need, single sign-on so technicians authenticate through the same identity provider as everything else, and email-to-ticket so a user can open a request just by sending mail. This is the same set of concepts a enterprise service desk implements (queues, ticket rules, LDAP/SSO, email-to-ticket), so building it end to end is how I learned what the tool is doing underneath.

## The build

The stack is AlmaLinux 10 on a DigitalOcean VPS, native LAMP rather than a control panel, so I configured each layer myself: Apache (httpd), PHP 8.3, and MariaDB. AlmaLinux runs SELinux in enforcing mode, which shaped real parts of the build (see what broke).

### Part A: provision and harden

I hardened the box before anything else went on it, working from an established Linux server hardening checklist. The SSH config disabled root login and password auth, went key-only, raised logging to `VERBOSE`, and turned off the forwarding and tunneling features I had no use for:

```
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
LogLevel VERBOSE
X11Forwarding no
AllowTcpForwarding no
AllowAgentForwarding no
PermitEmptyPasswords no
```

The one part I did not paste blindly was the algorithm list. That checklist predates post-quantum SSH, so its `KexAlgorithms` line is built from classical curves only. Copying it verbatim would have overridden the defaults and stripped out something AlmaLinux 10 gives you for free: OpenSSH 9.9 ships with post-quantum hybrid key exchange (`mlkem768x25519-sha256`, alongside the `sntrup761x25519-sha512` that has been a default since OpenSSH 9.0). Pinning an older hardcoded list would have quietly downgraded the connection to pre-quantum key agreement. So rather than paste the checklist's line verbatim, I prepended the two post-quantum methods to it and kept its classical curves as fallback. `sudo sshd -T | grep -i kexalgorithms` confirms the box negotiates a post-quantum method first:

```
kexalgorithms mlkem768x25519-sha256,sntrup761x25519-sha512,curve25519-sha256@libssh.org,ecdh-sha2-nistp521,ecdh-sha2-nistp384,ecdh-sha2-nistp256,diffie-hellman-group-exchange-sha256
```

Then the network. I locked SSH down to a single admin IP and ran two firewall layers as defense in depth, the DigitalOcean Cloud Firewall at the provider edge and firewalld on the host. They work together rather than competing: both are default-deny, so traffic has to be allowed at both layers to reach the box, and I kept the two allowlists consistent so they reinforce each other. The edge firewall drops unwanted traffic before it ever touches the droplet, and firewalld is the backstop if those edge rules ever change. The result is the same either way: port 22 only answered my address, while 80 and 443 stayed open to the world. I applied the same default-deny discipline outbound, not just inbound: the edge firewall's egress is an allowlist scoped to exactly what GLPI needs to reach (DNS and NTP, HTTP/HTTPS for package updates and certificate issuance, the SMTP relay ports, and IMAPS for email collection), so a compromised app could only talk to the few destinations the service legitimately uses.

Beyond the SSH and firewall config, I restricted SSH access to a dedicated `sshusers` group with `AllowGroups`, so even a valid key only gets in on an account I explicitly added to that group, and I did day-to-day work as a non-root user in `wheel` rather than as root. I enabled `dnf-automatic` so security patches apply unattended, and I deliberately left fail2ban out: with SSH source-locked to a single address at both firewall layers, brute-force attempts never reach sshd in the first place, so there is nothing for it to ban.

```
sudo dnf update -y
sudo dnf install -y firewalld policycoreutils-python-utils
sudo systemctl enable --now firewalld
# SSH: key-only, root off (Mozilla-based sshd_config), source-locked to my admin IP
sudo firewall-cmd --permanent --add-rich-rule='rule family=ipv4 source address=MY.ADMIN.IP/32 service name=ssh accept'
sudo firewall-cmd --permanent --remove-service=ssh
sudo firewall-cmd --permanent --add-service={http,https}
sudo firewall-cmd --reload
```

Running two firewalls is only defense in depth if their allowlists agree, and the pass surfaced one place they did not: firewalld shipped with Cockpit's management port open in its default zone, which the edge firewall never allowed. I removed it so both layers permit exactly the same traffic, which is the entire point of stacking them. This reuses the discipline from the VPS hardening lab.

### Part B: LAMP, GLPI, and SELinux

```
sudo dnf install -y mariadb-server && sudo systemctl enable --now mariadb
sudo mysql_secure_installation
# Bind MariaDB to loopback: GLPI is on the same host, so the DB never needs a routable socket
echo -e "[mariadbd]\nbind-address = 127.0.0.1" | sudo tee /etc/my.cnf.d/zz-bind-localhost.cnf
sudo systemctl restart mariadb
# AlmaLinux 10 ships PHP 8.3 by default, above GLPI 11's 8.2 minimum -- no module stream needed
sudo dnf install -y httpd php php-{cli,common,curl,gd,intl,ldap,mbstring,mysqlnd,xml,zip,bz2,bcmath,opcache}
sudo systemctl enable --now httpd
# GLPI 11.0.8 extracted to /var/www/glpi, vhost docroot = /var/www/glpi/public
sudo chown -R apache:apache /var/www/glpi
```

I deployed GLPI 11.0.8, the current security release. One package default was worth correcting: MariaDB shipped listening on every interface, so I bound it to loopback. Both firewall layers already dropped port 3306, but moving the socket off routable interfaces means the database stays unreachable from the network even if the firewalls were ever stripped, which is the point of layering.

SELinux needed explicit contexts and booleans, because enforcing mode blocks the web server from writing its data dirs and from reaching the network for LDAP, SAML, IMAP, and SMTP:

```
sudo semanage fcontext -a -t httpd_sys_rw_content_t "/var/www/glpi/(files|config|marketplace|plugins)(/.*)?"
sudo restorecon -Rv /var/www/glpi
sudo setsebool -P httpd_can_network_connect on
sudo setsebool -P httpd_can_sendmail on
```

The installer's environment check came back green on every required and security row, including all the PHP extensions GLPI 11 mandates. It raised two yellow advisories, both expected. It suggested enabling the `httpd_can_network_connect_db` SELinux boolean, which I left off: the broader `httpd_can_network_connect` I had already set covers the database connection plus the LDAP, SAML, IMAP, and SMTP traffic the integrations need, so the narrower boolean would have been redundant. It also flagged the native `sodium` extension as absent, but GLPI ships a pure-PHP polyfill, so the required ChaCha20-Poly1305 check still passed. From there the DB step connected to MariaDB on localhost as the `glpi` user, initialized the schema, and finished. I then deleted `install/install.php`, changed every default password, and disabled the three demo accounts, leaving a single hardened admin.

### Part C: TLS, then the integrations

TLS with certbot so the SSO reply URL is HTTPS:

```
sudo dnf install -y epel-release && sudo dnf install -y certbot python3-certbot-apache
sudo certbot --apache -d glpi.mydomain.com
```

Then the integrations that make it a real service desk:

- **Service catalog + intake templates.** I built a two-level ITIL category tree as the service catalog: Hardware (Laptop/Desktop, Peripheral), Software (Install request, License), Access (Account/Password, Permissions), and Network, each set visible in the self-service interface and valid for both incidents and requests. On top of it I built an intake form with GLPI 11's native Forms (no plugin), "New equipment / access request", with typed questions for category, a free-text need, and urgency. The form's ticket destination maps those answers straight into the ticket: the ITIL category comes from the category question and the priority from the urgency question, so a request auto-files into the right queue at the right urgency instead of landing in one undifferentiated pile. That answer-to-field mapping is the same idea as a KACE ticket rule, expressed in the form itself.
- **SAML SSO via Entra ID with just-in-time provisioning.** I wired GLPI to Microsoft Entra ID as the SAML identity provider with the samlSSO plugin, so technicians sign in through the same tenant that backs the email integration rather than a local GLPI password. The Entra enterprise app holds the SP entity ID and the ACS reply URL, and the plugin trusts Entra's signing certificate and SSO endpoint. Just-in-time provisioning creates the GLPI account on first login from the email claim, so I did not have to pre-stage users. The plugin's authentication log confirms the round-trip: a session shows both SAML Authed and GLPI Authed as true.
- **Email-to-ticket over IMAP, delegated to a shared Microsoft 365 mailbox.** Microsoft retired basic authentication for IMAP in Exchange Online, so a mailbox password is not an option and collection has to run over OAuth2. I registered an Entra app with the delegated `IMAP.AccessAsUser.All` permission and pointed GLPI's mail collector at `outlook.office365.com:993` over SSL with OAuth (the connection string ends in `imap-oauth-1`), authorizing as a licensed user that holds Full Access to the `support@` shared mailbox. GLPI logs in as the shared mailbox while the token belongs to the delegated user, so the support inbox stays sign-in-blocked with no service-account password to rotate. Entra also refuses to register the app until the OAuth redirect URI is HTTPS on a real hostname, so I set GLPI's URL base to the certbot TLS domain rather than the droplet IP, reusing the Part C certificate, and the generated redirect URI validated. GLPI refuses mail from unrecognized senders by default, so to let any user open a request by email I enabled anonymous ticket intake. An inbound email then opened a ticket with its request source recorded as E-Mail.
- **Outbound notifications via SMTP2GO.** DigitalOcean blocks outbound SMTP, so GLPI could not send mail directly. I routed notifications through SMTP2GO as an authenticated TLS relay on port 2525, the one submission port the provider leaves open after 25 and 587, with a verified sender, so ticket and assignment mail actually leaves the box. The diagnosis is under "what broke."

GLPI's notification settings went green the moment I saved them, and a config that looks correct is not the same as one that works. The real test is whether mail leaves the box, and on this host it did not.

DigitalOcean blocks outbound SMTP on every droplet by default. Their documented policy blocks ports 25, 465, and 587 to prevent spam and abuse, and points you at a third-party email provider instead, which is exactly the role SMTP2GO plays here. So before trusting GLPI's status I tested the egress paths directly with netcat:

```
nc -vz -w 10 smtp.gmail.com 25       # exit=1, Network is unreachable / TIMEOUT
nc -vz -w 10 mail.smtp2go.com 587    # every relay IP TIMEOUT, no connection
nc -vz -w 10 mail.smtp2go.com 2525   # Connected to ...:2525, exit=0
```

Port 25 to a public mail server failed with the network unreachable, and the standard submission port 587 timed out against every one of SMTP2GO's addresses. The only port that opened was 2525, the alternate submission port relays publish for exactly this case. That single connected line is the diagnosis: the block is upstream at the provider, not in GLPI and not in my own firewall, and the way out is the port the provider leaves open.

So I pointed GLPI's outbound mail at SMTP2GO as an authenticated relay rather than trying to send directly: host `mail.smtp2go.com`, port 2525, TLS, a verified sender, and SMTP credentials kept out of any screenshot.

```
# GLPI > Setup > Notifications > Email notifications settings
SMTP host:  mail.smtp2go.com
SMTP port:  2525          # 25 and 587 blocked upstream; 2525 is the open submission port
Security:   TLS (STARTTLS)
Auth:       SMTP2GO verified sender + SMTP user (credentials not shown)
```

Then I verified the outcome instead of trusting the save. GLPI's built-in send test returned the whole SMTP conversation: the relay answered, `STARTTLS` brought up TLS, authentication succeeded, and the message came back `250 OK` with a queued id. GLPI reported the send as a success, which is the proof that mail leaves the box, not just that the form accepted my settings.

The other thing I planned for rather than tripped over was SELinux. Enforcing mode would block httpd from writing GLPI's data directories and from opening the outbound connections the relay, IMAP, and SSO need, so I set the file contexts and the `httpd_can_network_connect` and `httpd_can_sendmail` booleans up front and checked the before-and-after labels instead of waiting for a denial. No AVC was ever logged, which is the point: the contexts were correct before the first request reached them.

The lesson is the same one twice. A green save button and a freshly relabeled file both have to be verified against what the system actually does, not taken at face value.

## What I would do differently in production

For a real deployment I would not run the database on the same box as the app, and I would put GLPI behind a reverse proxy with the database on its own host so each layer scales and fails independently. I would move secrets (the DB password, the SMTP2GO key) into a managed secret store rather than config files, set up scheduled database backups with a tested restore, and front the login with Conditional Access through the same Entra tenant that handles SSO. I would also write an SELinux policy module for any custom paths instead of leaning on broad booleans, so the box stays least-privilege rather than opened up.

## Evidence

![The provider-edge firewall: a default-deny allowlist in both directions, with inbound limited to SSH (from my admin IP), HTTP, and HTTPS, and egress scoped to only the destinations GLPI needs.](screenshots/glpi-do-cloud-firewall.png)

<sub><b>Fig 1.</b> <i>The provider-edge firewall: a default-deny allowlist in both directions, with inbound limited to SSH (from my admin IP), HTTP, and HTTPS, and egress scoped to only the destinations GLPI needs.</i></sub>

![The host firewall behind it: firewalld allowing HTTP and HTTPS to anyone while SSH answers only my admin IP, the second of the two enforcement layers.](screenshots/glpi-vps-firewalld.png)

<sub><b>Fig 2.</b> <i>The host firewall behind it: firewalld allowing HTTP and HTTPS to anyone while SSH answers only my admin IP, the second of the two enforcement layers.</i></sub>

![SSH locked to key-only auth with root login disabled, and the key exchange showing a post-quantum method first, the OpenSSH 9.9 hardening AlmaLinux 10 makes available.](screenshots/glpi-vps-sshd-hardened.png)

<sub><b>Fig 3.</b> <i>SSH locked to key-only auth with root login disabled, and the key exchange showing a post-quantum method first, the OpenSSH 9.9 hardening AlmaLinux 10 makes available.</i></sub>

![The post-quantum key exchange in detail: the methods this OpenSSH build supports and the effective negotiation order, with a PQ method ahead of the classical curves.](screenshots/glpi-vps-sshd-kex.png)

<sub><b>Fig 4.</b> <i>The post-quantum key exchange in detail: the methods this OpenSSH build supports and the effective negotiation order, with a PQ method ahead of the classical curves.</i></sub>

![A non-root administrative user in the wheel and sshusers groups, the account used for day-to-day administration once root SSH login was disabled.](screenshots/glpi-vps-daily-user.png)

<sub><b>Fig 5.</b> <i>A non-root administrative user in the wheel and sshusers groups, the account used for day-to-day administration once root SSH login was disabled.</i></sub>

![Unattended security updates: the dnf-automatic timer enabled and scheduled, so the box patches itself between build sessions.](screenshots/glpi-vps-dnf-automatic.png)

<sub><b>Fig 6.</b> <i>Unattended security updates: the dnf-automatic timer enabled and scheduled, so the box patches itself between build sessions.</i></sub>

![Before: MariaDB listening on all interfaces (0.0.0.0 and [::]), the package default.](screenshots/glpi-vps-mariadb-listen-before.png)

<sub><b>Fig 7.</b> <i>Before: MariaDB listening on all interfaces (0.0.0.0 and [::]), the package default.</i></sub>

![After: MariaDB bound to 127.0.0.1 only, so the database socket sits on no routable interface even with both firewalls in place.](screenshots/glpi-vps-mariadb-listen-after.png)

<sub><b>Fig 8.</b> <i>After: MariaDB bound to 127.0.0.1 only, so the database socket sits on no routable interface even with both firewalls in place.</i></sub>

![PHP 8.3.31, the default on AlmaLinux 10 and above GLPI 11's 8.2 minimum, confirmed before the install.](screenshots/glpi-php-version.png)

<sub><b>Fig 9.</b> <i>PHP 8.3.31, the default on AlmaLinux 10 and above GLPI 11's 8.2 minimum, confirmed before the install.</i></sub>

![Before: the GLPI files and config directories under the read-only httpd_sys_content_t type, which would block the installer from writing them under enforcing SELinux.](screenshots/glpi-selinux-httpd-before.png)

<sub><b>Fig 10.</b> <i>Before: the GLPI files and config directories under the read-only httpd_sys_content_t type, which would block the installer from writing them under enforcing SELinux.</i></sub>

![After: restorecon relabeling those trees to the read-write httpd_sys_rw_content_t type, the correct fix that lets GLPI write its data without disabling SELinux.](screenshots/glpi-selinux-httpd-after.png)

<sub><b>Fig 11.</b> <i>After: restorecon relabeling those trees to the read-write httpd_sys_rw_content_t type, the correct fix that lets GLPI write its data without disabling SELinux.</i></sub>

![SELinux httpd booleans enabled so the web server can reach the network and send mail under enforcing mode.](screenshots/glpi-selinux-booleans.png)

<sub><b>Fig 12.</b> <i>SELinux httpd booleans enabled so the web server can reach the network and send mail under enforcing mode.</i></sub>

![The GLPI 11 installer's environment check: every required and security prerequisite passing, including all mandatory PHP extensions.](screenshots/glpi-install-wizard-1.png)

<sub><b>Fig 13.</b> <i>The GLPI 11 installer's environment check: every required and security prerequisite passing, including all mandatory PHP extensions.</i></sub>

![The rest of the environment check: the only advisories are two expected yellows, a redundant SELinux DB boolean and the emulated sodium polyfill, nothing blocking.](screenshots/glpi-install-wizard-2.png)

<sub><b>Fig 14.</b> <i>The rest of the environment check: the only advisories are two expected yellows, a redundant SELinux DB boolean and the emulated sodium polyfill, nothing blocking.</i></sub>

![Installation complete: schema created, default data imported, and security keys generated on the self-managed stack.](screenshots/glpi-install-wizard-complete.png)

<sub><b>Fig 15.</b> <i>Installation complete: schema created, default data imported, and security keys generated on the self-managed stack.</i></sub>

![GLPI served over HTTPS with a valid certificate, the prerequisite for a real SSO reply URL.](screenshots/glpi-https-login.png)

<sub><b>Fig 16.</b> <i>GLPI served over HTTPS with a valid certificate, the prerequisite for a real SSO reply URL.</i></sub>

![The service catalog: a two-level ITIL category tree (Hardware, Software, Access, and Network, each with sub-categories) so requests sort into real queues instead of one free-text pile.](screenshots/glpi-service-catalog.png)

<sub><b>Fig 17.</b> <i>The service catalog: a two-level ITIL category tree (Hardware, Software, Access, and Network, each with sub-categories) so requests sort into real queues instead of one free-text pile.</i></sub>

![The intake form's ticket destination: form answers mapped into the ticket, with the ITIL category and urgency pulled straight from the requester's selections, the routing equivalent of a KACE ticket rule expressed in the form.](screenshots/glpi-intake-template.png)

<sub><b>Fig 18.</b> <i>The intake form's ticket destination: form answers mapped into the ticket, with the ITIL category and urgency pulled straight from the requester's selections, the routing equivalent of a KACE ticket rule expressed in the form.</i></sub>

![The same form as the requester sees it in the self-service catalog: a category dropdown, a description field, and urgency, the front end of the answer-to-ticket mapping above.](screenshots/glpi-intake-preview.png)

<sub><b>Fig 19.</b> <i>The same form as the requester sees it in the self-service catalog: a category dropdown, a description field, and urgency, the front end of the answer-to-ticket mapping above.</i></sub>

![The plugin's authentication log after a federated login: both SAML Authed and GLPI Authed show Yes for the session, proving the Entra round-trip and the GLPI sign-in completed end to end.](screenshots/glpi-sso-login-success.png)

<sub><b>Fig 20.</b> <i>The plugin's authentication log after a federated login: both SAML Authed and GLPI Authed show Yes for the session, proving the Entra round-trip and the GLPI sign-in completed end to end.</i></sub>

![The GLPI mail collector reading a shared Microsoft 365 mailbox: M365 IMAP over SSL with OAuth and no stored password, the connection string showing the imap-oauth provider, logging in as the support inbox through delegated access.](screenshots/glpi-imap-receiver.png)

<sub><b>Fig 21.</b> <i>The GLPI mail collector reading a shared Microsoft 365 mailbox: M365 IMAP over SSL with OAuth and no stored password, the connection string showing the imap-oauth provider, logging in as the support inbox through delegated access.</i></sub>

![A ticket opened straight from an inbound email, its request source recorded as E-Mail and status New, with no self-service portal involved.](screenshots/glpi-imap-ticket.png)

<sub><b>Fig 22.</b> <i>A ticket opened straight from an inbound email, its request source recorded as E-Mail and status New, with no self-service portal involved.</i></sub>

![Diagnosing the mail path with netcat: outbound port 25 is unreachable and even submission port 587 times out against every relay address, while port 2525 connects. The block is upstream at the provider, which is why notifications have to go through a relay on the open port.](screenshots/glpi-smtp-port-block.png)

<sub><b>Fig 23.</b> <i>Diagnosing the mail path with netcat: outbound port 25 is unreachable and even submission port 587 times out against every relay address, while port 2525 connects. The block is upstream at the provider, which is why notifications have to go through a relay on the open port.</i></sub>

![GLPI's send-test transcript through the SMTP2GO relay: STARTTLS negotiated, authentication succeeded, and the message accepted with a 250 OK, GLPI reporting Success. The outbound path works end to end after the port 25 and 587 block.](screenshots/glpi-smtp2go-relay.png)

<sub><b>Fig 24.</b> <i>GLPI's send-test transcript through the SMTP2GO relay: STARTTLS negotiated, authentication succeeded, and the message accepted with a 250 OK, GLPI reporting Success. The outbound path works end to end after the port 25 and 587 block.</i></sub>

## Takeaway

> I built a full ITSM service desk on a self-managed AlmaLinux server: a real service catalog with per-category intake, Entra ID single sign-on, and email-to-ticket, then made outbound notifications work by diagnosing a blocked SMTP port and routing through a relay. The part that matters is that I ran the same concepts a commercial service desk like KACE implements, queues, ticket rules, SSO, and email-to-ticket, so I understand what the tool is doing underneath rather than just clicking through it. A config that looks correct and a config that works are two different things, and I test the outcome.
