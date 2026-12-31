<sub><b>HOME LAB // PROXMOX VE, WINDOWS SERVER 2022, ACTIVE DIRECTORY, PFSENSE</b></sub>

# The Rule Above the Ruleset: Diagnosing Shadowing Firewall Rules

**Steven Thebodeau**

<table>
<tr><th align="left">Date</th><td>August 8, 2026</td></tr>
<tr><th align="left">Environment</th><td>Proxmox VE 9.2, Windows Server 2022, pfSense CE 2.8.1-RELEASE, Active Directory, 802.1Q VLANs</td></tr>
<tr><th align="left">Skills</th><td>Hypervisor migration, firewall administration, least-privilege segmentation, rule diagnosis via packet analysis and firewall counters, Active Directory hardening, Windows Server administration, Kerberos authentication</td></tr>
</table>

---

I migrated my domain controller from VMware Workstation onto Proxmox, built a Windows client on a separate VLAN, and replaced the temporary allow-everything rule with a least-privilege ruleset that permits 8 TCP ports and 5 UDP ports to the DC and denies everything else. The moment I deployed the rules, the client lost the domain. When I started investigating, I discovered the rules weren't even being evaluated. A rule from an earlier lab session, one I'd written months before and forgotten I owned, sat above my new ruleset with `quick` set and was blocking everything. The firewall log gave me the tracker ID. The rule counter showed me the diagnosis. The Kerberos ticket cache gave me proof that segmentation actually worked once I fixed it.

## The goal

I wanted real proof that a Windows client could join an Active Directory domain across a firewall boundary using least-privilege rules. The segmentation lab I'd run earlier used a live ISO pinging a gateway address as proof. That proved the firewall allowed it. This one needed to prove I could write rules that specifically *permit* Kerberos and SMB while blocking everything else, and then demonstrate both directions on the same machine at the same moment: successful domain authentication while RDP, ICMP, and the management interface got denied and logged.

The practical reason was to move the domain controller to Proxmox where it belongs, off the VMware host. The real reason was to understand whether I could design a firewall rule set instead of just deploying one.

## The build

Moving a single domain controller is one-way traffic. There's no replication partner, so if both the old and new copies ever run at the same time the Active Directory directory will diverge into a USN rollback state, and there's no clean recovery. That meant everything else in the plan had to flow from that single constraint.

The safety measures came first. I made a system state backup stored off both hosts as rollback for "the directory got corrupted," and a VMDK-level disk backup as rollback for "the migration process broke something." The two protect against different failures. A system state backup can't fix a disk problem. A disk backup won't fix a damaged directory inside an intact filesystem. I captured `dcdiag /v` before touching anything so I'd have something to diff against when the migration completed.

The actual migration was five steps. Uninstall VMware Tools while you still have a working environment. Clean shutdown, never suspend. Remove the network adapter from the old VM's config entirely so a stray double-click can't boot a second DC on the wire. Boot the Proxmox host with the imported disk on SATA first, because Windows has no VirtIO storage driver until you install one. Then swap the boot disk to VirtIO and delete the temporary SATA device.

```bash
# Import the VMDK from the VMware host
qm disk import 102 /root/Server01.vmdk vmstore --format qcow2
# Boot from SATA first so Windows can find the disk
qm set 102 --sata0 vmstore:102/vm-102-disk-1.qcow2
qm set 102 --boot order=sata0
# Add a throwaway 1GB disk to verify VirtIO driver installs and loads
qm set 102 --scsi1 vmstore:1
```

That throwaway disk is more important than it looks. Installing the VirtIO driver registers it, and a 1GB disk showing up in Windows Disk Management is what proves the driver actually loaded instead of just sitting in the driver store. Present and loaded are two different states.

Then swap the boot disk to VirtIO once the driver is in place:

```bash
qm set 102 --delete sata0
qm set 102 --scsi0 vmstore:102/vm-102-disk-1.qcow2,discard=on,ssd=on,iothread=on
qm set 102 --delete scsi1
qm set 102 --boot order=scsi0
```

Before anything else touched the domain, I fixed time. Kerberos tolerates 5 minutes of clock skew, and V2V migrations routinely land outside that. The PDC emulator should sync from external NTP, not from the hypervisor.

```powershell
w32tm /config /manualpeerlist:"time.nist.gov,0x9" /syncfromflags:manual /reliable:yes /update
```

The old VMware NIC was still registered with the static IP claimed against it, so setting that address on the new VirtIO adapter failed with "already assigned to another adapter." I made the ghost device visible and uninstalled it:

```
set devmgr_show_nonpresent_devices=1
start devmgmt.msc
```

Then View > Show hidden devices and uninstalled the greyed out adapter.

The last bit was what turned this from a migration exercise into a segmentation exercise: pinning the domain controller's RPC ports.

Active Directory's RPC endpoints normally land somewhere in the dynamic range 49152-65535, and no reasonable firewall rule contains 16,000 ports. Two registry values and a reboot fix that:

| Service | Registry key | Value |
|---|---|---|
| NTDS | `HKLM\SYSTEM\CurrentControlSet\Services\NTDS\Parameters\TCP/IP Port` | 38901 |
| Netlogon | `HKLM\SYSTEM\CurrentControlSet\Services\Netlogon\Parameters\DCTcpipPort` | 38902 |

```powershell
Get-NetTCPConnection -State Listen -LocalPort 38901,38902
```

This is the step that transforms the whole exercise from "allow the workstations VLAN to the server VLAN" into least-privilege design. Without pinned ports there's no way to write rules that are worth writing.

I built the rule set with four aliases. A host alias for the DC, port lists for AD's TCP and UDP services, and a network alias spanning all four lab segments:

| Name | Type | Contents |
|---|---|---|
| `DC01` | Host | 192.168.10.10 |
| `AD_TCP` | Port | 53 88 135 389 445 464 3268 38901:38902 |
| `AD_UDP` | Port | 53 88 123 389 464 |
| `LAB_NETS` | Network | 192.168.10.0/24 192.168.20.0/24 192.168.30.0/24 192.168.40.0/24 |

Then four rules on the WORKSTATIONS interface, in this order:

```
1  PASS   TCP  WORKSTATIONS net -> DC01 : AD_TCP
2  PASS   UDP  WORKSTATIONS net -> DC01 : AD_UDP
3  BLOCK  any  WORKSTATIONS net -> LAB_NETS        (logged)
4  PASS   any  WORKSTATIONS net -> any
```

Rule 3 is the one that makes segmentation real. It's also easy to omit. An "allow to any" rule on an internal interface does not stop at the internet. `any` includes 192.168.10.0/24. Without an explicit block above it, rule 4 quietly permits every VLAN you just spent an hour restricting.

UDP 123 in the `AD_UDP` list is worth understanding. Domain members sync time from the DC, and leaving it out breaks Kerberos eventually. The failure looks like it has nothing to do with time.

## What broke and how I fixed it

### The backup disk wouldn't initialize

I'd added a virtual disk for the system state backup and Windows wouldn't let me do anything with it.

Windows Server defaults new disks to Offline status with the `OfflineShared` SAN policy, because shared storage gets moved between hosts and you don't want it coming online unexpectedly. Client Windows brings new disks online automatically.

```powershell
Get-Disk
Set-Disk -Number 1 -IsOffline $false
Set-Disk -Number 1 -IsReadOnly $false
Initialize-Disk -Number 1 -PartitionStyle GPT
New-Partition -DiskNumber 1 -UseMaximumSize -DriveLetter E
Format-Volume -DriveLetter E -FileSystem NTFS -NewFileSystemLabel Backup -Confirm:$false
```

### Post-migration event log noise that read like damage

`dcdiag` came back with 2 failures: `DFSREvent` and `SystemLog`. Both of those tests scan the event log and fail if there's an Error-level entry anywhere in the last 24 hours. After a V2V migration that's close to guaranteed.

The DFS Replication log had 3 errors, then this:

```
Event 4602: The DFS Replication service successfully initialized the SYSVOL replicated folder at local
path C:\Windows\SYSVOL\domain. This member is the designated primary member for this replicated folder.
No user action is required.
```

4602 is the resolution. It also rules out event 2213, the dirty shutdown halt that a V2V usually triggers and that doesn't clear on its own. A halted DFSR can't fire 4602.

ADWS logged 3 errors at 7:49:03, 7:50:03 and 7:51:03. Exactly 60 seconds apart, three times, then nothing. That's the service retrying on its timer while AD DS was still starting, then succeeding on the 4th attempt. The missing 7:52 entry is the proof it recovered.

The real lesson was that event log timestamps carried more information than the message text. Even spacing that stops is a retry loop that won. Irregular spacing that continues is a condition. I read the intervals before I read a single message body.

### The rule that shadowed my rule set

This is the one worth keeping.

I removed the temporary allow-everything rule, deployed the 4 real rules, and the client immediately lost the domain. `gpupdate` failed with "lack of network connectivity to a domain controller." `nslookup` against the DC timed out.

I checked everything that made sense. The DC's IP, gateway, and DNS were correct. DNS was listening on 192.168.10.10:53. The service was running. pfSense could ping the DC at 0.4ms latency. Every alias was exactly what it should be. All 4 rules were correctly formed.

Two things pointed the way. First, rules 1, 2 and 3 all showed 0 bytes matched, ever, while rule 4 showed 332 MiB. Traffic was reaching the interface and bypassing 3 of the 4 rules entirely. Second, `dig` from the jump box on VLAN 30 got a clean authoritative answer. The DC was fine. The problem was specific to VLAN 20.

A packet capture on `vtnet1.20` settled it:

```
23:55:15.958847 IP 192.168.20.50.63565 > 192.168.10.10.53: UDP, length 44
23:55:17.971574 IP 192.168.20.50.63566 > 192.168.10.10.53: UDP, length 58
23:55:19.974969 IP 192.168.20.50.63567 > 192.168.10.10.53: UDP, length 48
```

Three DNS queries in, nothing back, nothing forwarded. pfSense was dropping them. I stopped guessing and read the firewall log entry for the block:

```
@100 block drop in log quick on vtnet1.20 inet
     from <OPT1__NETWORK:1> to <LAN__NETWORK:1>
     label "USER_RULE" label "id:1781987012" ridentifier 1781987012
```

Tracker ID 1781987012. That was the rule from the segmentation lab back in June. The one I'd quoted as the centerpiece evidence in the pfSense migration writeup. It uses interface network macros instead of the new aliases, it sat above the new rule set, and `quick` means it wins outright and stops evaluating.

It had been invisible for two reasons. My rules screenshot was cropped just below it. And the domain join had worked earlier because I'd put the temporary allow rule above it, so deleting the temporary rule handed control straight back to a rule I'd forgotten I owned.

I deleted it. Rule 3 already does the same job across all 4 lab networks instead of just 1.

There was a second rule from the same June session, tracker 1781986911, which shows up in the firewall log blocking IGMP membership reports to 224.0.0.22. Adjacent tracker ID, so they were created minutes apart. It's not in the visible rule set on any tab, so it went out in the same cleanup and those log lines are from before I clicked Apply.

The lesson was sharper than "oops, I forgot a rule." A rule can be correct, well formed, and completely inert. The counters were telling that story the entire session and I was reading them as a display quirk before I read them as evidence. A rule with zero bytes matched while traffic it should match is flowing is not a rule that's working.

Also worth naming: the thing that broke my new design was my own earlier work, still doing exactly what I'd asked it to. Old rules don't announce themselves when a new design makes them redundant. pfSense gives no warning when a broad block shadows a narrow pass below it.

### And then I forgot to click Apply

With the rule order finally correct, the client still failed. pfSense holds rule changes until you apply them, and I'd navigated away to edit an alias without doing it. The yellow banner had been on screen the entire time.

Worth putting last, because it's the one that cost me the least and embarrassed me the most. An hour of careful diagnosis does not protect you from the button.

## What I would do differently in production

**Never migrate the only DC.** Stand up a second one, let it replicate, move the first, verify, then either move or rebuild the second. The entire "move not copy" constraint exists because there's only 1. With 2, this is a routine maintenance task instead of a one-way door.

**Write the rollback trigger down before starting.** I had a rollback path the whole time and I never wrote down what specifically would make me use it. Deciding that under pressure at midnight is how people talk themselves into pushing forward.

**Track rule provenance.** The rule that shadowed my rule set had a tracker ID, a label, and no description saying what lab created it or why. A description field costs nothing and would have surfaced the collision immediately.

**Audit for redundant rules after any rule set change.** Adding rules is the visible part. Finding the older rules that the new design makes redundant is the part nobody schedules, and it's where the shadowing came from.

**Test from a third vantage point.** The jump box on VLAN 30 proved the DC was healthy while VLAN 20 was failing. One machine tells you something is broken. A second machine on a different path tells you where.

**LDAPS instead of LDAP.** The rule set allows 389 and 3268 in the clear. Production wants 636 and 3269 with a certificate from the internal CA and LDAP signing enforced.

## Evidence

**The counters, before and after deleting the shadowing rule.** This is the piece I would lead with. Identical rule set, identical order, nothing edited. The only change was removing the rule that sat above it:

![During the failure: rules 1, 2 and 3 all at 0/0 B while rule 4 carries 332.51 MiB](screenshots/pfsense-workstations-ruleset-shadowed.png)

<sub><b>Fig 1.</b> <i>During the failure: rules 1, 2 and 3 all at 0/0 B while rule 4 carries 332.51 MiB</i></sub>

![After deleting the shadowing rule: every rule matching traffic, including 10 live states on the UDP pass](screenshots/pfsense-workstations-ruleset-working.png)

<sub><b>Fig 2.</b> <i>After deleting the shadowing rule: every rule matching traffic, including 10 live states on the UDP pass</i></sub>

| Rule | Shadowed | Working |
|---|---|---|
| 1  PASS TCP -> DC01 : AD_TCP | 0 / 0 B | 0 / 770 KiB |
| 2  PASS UDP -> DC01 : AD_UDP | 0 / 0 B | 10 / 167 KiB |
| 3  BLOCK any -> LAB_NETS | 0 / 0 B | 0 / 21 KiB |
| 4  PASS any -> any | 0 / 332.51 MiB | 6 / 527.19 MiB |

Three rules that had never matched a single byte now carry traffic. Rule 2 holds 10 live states, which is the DNS, Kerberos and NTP chatter of a domain member doing its job. Rule 3 sitting at 21 KiB is denials being counted rather than staying theoretical.

Rule 1 showing 0 states against 770 KiB is worth understanding rather than worrying about. TCP states close when the connection does, so a zero there means the LDAP and SMB conversations completed and tore down cleanly. Bytes are cumulative, states are current. They answer two different questions.

**The DC survived intact.** Every directory test in `dcdiag` passed. Diffing the before and after output, filtered to verdicts only, left 2 differences and both were event log scanners:

```powershell
$before = Select-String C:\dcdiag-before.txt -Pattern 'passed test|failed test' | % { $_.Line.Trim() }
$after  = Select-String C:\dcdiag-after.txt  -Pattern 'passed test|failed test' | % { $_.Line.Trim() }
Compare-Object $before $after
```

**SYSVOL healthy after the move:**

```
Event 4602: successfully initialized the SYSVOL replicated folder at local path C:\Windows\SYSVOL\domain.
This member is the designated primary member for this replicated folder. No user action is required.
```

**Before and after on the network adapter line:** Same hostname, same address, same gateway, same DNS. The hardware underneath changed completely:

![Intel 82574L adapter, pre-migration](screenshots/dc-ipconfig-before-vmware.png)

<sub><b>Fig 3.</b> <i>Intel 82574L adapter, pre-migration</i></sub>

![Red Hat VirtIO adapter, post-migration, same IP](screenshots/dc-ipconfig-after-proxmox.png)

<sub><b>Fig 4.</b> <i>Red Hat VirtIO adapter, post-migration, same IP</i></sub>

The description line is the one to read. `Intel(R) 82574L` becomes `Red Hat VirtIO Ethernet Adapter`. That's the paravirtualized driver actually bound and running rather than sitting in the driver store. The adapter also renamed itself from `Ethernet0` to `Ethernet`, which is Windows detecting new hardware and building a new connection. That same event left the ghost NIC holding the old static IP.

**The aliases the rule set is built from:**

![DC01 resolves to the single domain controller, LAB_NETS covers all four lab segments](screenshots/pfsense-ip-aliases.png)

<sub><b>Fig 5.</b> <i>DC01 resolves to the single domain controller, LAB_NETS covers all four lab segments</i></sub>

And the port lists, including the pinned RPC ports as a range:

![AD_TCP carries 53, 88, 135, 389, 445, 464, 3268 and the pinned range 38901:38902, AD_UDP carries 53, 88, 123, 389, 464](screenshots/pfsense-port-aliases.png)

<sub><b>Fig 6.</b> <i>AD_TCP carries 53, 88, 135, 389, 445, 464, 3268 and the pinned range 38901:38902, AD_UDP carries 53, 88, 123, 389, 464</i></sub>

**What it replaced:** One rule, WORKSTATIONS to SERVERS, any protocol, any port, labeled TEMPORARY:

![The temporary allow-everything rule used to complete the domain join](screenshots/pfsense-permissive-rule-temporary.png)

<sub><b>Fig 7.</b> <i>The temporary allow-everything rule used to complete the domain join</i></sub>

**Name resolution across the boundary, once the rules were right:**

![nslookup from the VLAN 20 client returns the domain controller SRV record with priority, weight, port 389, and the DC's address](screenshots/client-nslookup.png)

<sub><b>Fig 8.</b> <i>nslookup from the VLAN 20 client returns the domain controller SRV record with priority, weight, port 389, and the DC's address</i></sub>

![The client reports itself as a member of lab.local](screenshots/client-domain-joined.png)

<sub><b>Fig 9.</b> <i>The client reports itself as a member of lab.local</i></sub>

**Kerberos tickets, which is the evidence that actually matters.**

```
Cached Tickets: (5)

#0> Client: steven.tech @ LAB.LOCAL
    Server: krbtgt/LAB.LOCAL @ LAB.LOCAL
    Ticket Flags 0x60a10000 -> forwardable forwarded renewable pre_authent
    Cache Flags: 0x2 -> DELEGATION

#1> Client: steven.tech @ LAB.LOCAL
    Server: krbtgt/LAB.LOCAL @ LAB.LOCAL
    KerbTicket Encryption Type: AES-256-CTS-HMAC-SHA1-96
    Ticket Flags 0x40e10000 -> forwardable renewable initial pre_authent name_canonicalize
    Cache Flags: 0x1 -> PRIMARY
    Kdc Called: WIN-9HTCP6U2CVC

#2> Server: ldap/WIN-9HTCP6U2CVC.lab.local @ LAB.LOCAL
#3> Server: cifs/WIN-9HTCP6U2CVC.lab.local/lab.local @ LAB.LOCAL
#4> Server: LDAP/WIN-9HTCP6U2CVC.lab.local/lab.local @ LAB.LOCAL
```

Two ticket-granting tickets and three service tickets.

![Five cached Kerberos tickets on the VLAN 20 client, all AES-256, all issued by the domain controller on VLAN 10](screenshots/client-klist-tickets.png)

<sub><b>Fig 10.</b> <i>Five cached Kerberos tickets on the VLAN 20 client, all AES-256, all issued by the domain controller on VLAN 10</i></sub>

`Test-ComputerSecureChannel` returning True proves the machine account works. The ticket cache proves something stronger. Each of those three service tickets is a separate round trip to the KDC that crossed the VLAN boundary and came back. The `ldap/` ticket used TCP 389, the `cifs/` ticket used TCP 445, and the TGTs used TCP and UDP 88. Every port in `AD_TCP` that AD actually needs has a receipt in that cache. The `initial` flag on #1 means it came from a real password authentication rather than a cached credential, and `pre_authent` means the KDC challenged and the client answered. AES-256 across all 5 means no RC4 fallback anywhere in the exchange.

A successful ping would have told me a route existed. This tells me a Key Distribution Center on one segment issued credentials to a client on another, through the specific ports I opened, and refused everything else.

**And everything outside the rule set denied, from the same machine at the same time:**

![RDP to the DC, ping to the DC, and HTTPS to the pfSense SERVERS interface all fail from the same client that just authenticated](screenshots/client-denied-rdp-ping-https.png)

<sub><b>Fig 11.</b> <i>RDP to the DC, ping to the DC, and HTTPS to the pfSense SERVERS interface all fail from the same client that just authenticated</i></sub>

```
WORKSTATIONS  USER_RULE (1786227230)  192.168.20.50:51295 -> 192.168.10.10:3389   TCP:S
WORKSTATIONS  USER_RULE (1786227230)  192.168.20.50       -> 192.168.10.10        ICMP
WORKSTATIONS  USER_RULE (1786227230)  192.168.20.50:51297 -> 192.168.10.1:443     TCP:S
WORKSTATIONS  USER_RULE (1786227230)  192.168.20.50       -> 192.168.10.1         ICMP
```

![The firewall log attributing each denial to rule 1786227230 by tracker ID, not to the default deny](screenshots/pfsense-firewall-block-log.png)

<sub><b>Fig 12.</b> <i>The firewall log attributing each denial to rule 1786227230 by tracker ID, not to the default deny</i></sub>

The 192.168.10.1:443 line is the sharpest one. SERVERS holds the `lan` role, which means it carries pfSense's implicit anti-lockout permission for management access. VLAN 20 still gets nothing. That's the boundary holding against the interface with the most inherited privilege.

**Update, August 9, 2026.** That inherited privilege is gone as well. An `FW_MANAGEMENT` port alias, a pass from ADMIN subnets to This Firewall (self) on it, a logged block from SERVERS subnets to the same, and the anti-lockout rule disabled under System > Advanced > Admin Access.

The order was the whole exercise. pfSense inserts the anti-lockout rule at the top of the LAN rule set, ahead of user rules, so the SERVERS block cannot match a byte until anti-lockout is off. Until then it reads 0/0 B and looks like a rule I got wrong. Another rule sitting above the rule set and winning outright, except this one ships that way on purpose. So I confirmed the ADMIN rule was carrying real bytes before disabling anything, since it was about to be the only way in.

```
SERVERS  USER_RULE (1786278946)  192.168.10.10:56314 -> 192.168.10.1:443  TCP:SEC
SERVERS  USER_RULE (1786278946)  192.168.10.10:56314 -> 192.168.10.1:443  TCP:SEC
```

![DC01 denied the pfSense web interface, attributed to rule 1786278946 by tracker ID rather than the default deny](screenshots/pfsense-admin-only-segmentation.png)

<sub><b>Fig 13.</b> <i>DC01 denied the pfSense web interface, attributed to rule 1786278946 by tracker ID rather than the default deny</i></sub>

Same source port on both lines a second apart, so that is a browser's SYN retransmit rather than one stray packet. The domain controller can no longer administer the firewall that segments it.

## Honest limits

Still 1 domain controller, so the "never migrate your only DC" advice above is advice I couldn't follow here. Still 1 pfSense VM and 1 physical NIC.

No LDAPS. The rule set allows 389 and 3268 rather than 636 and 3269, because the DC has no server certificate yet. Domain member traffic over 389 is signed and sealed by Kerberos so it isn't in the clear, but a simple bind would be, and the DC has no certificate-backed identity to present.

The client is a 90-day evaluation build, so this lab has an expiry date on it.

The VLANs still exist only inside the host. `vmbr1` has `bridge-ports none`, so nothing physical has ever been on these segments and no real switch has been asked to carry the trunk.

**Update, August 9, 2026.** Closed. The i350-T4 went in, `vmbr1` took `bridge-ports enp1s0f0` with `bridge-vids` pruned from `2-4094` to `10 20 30 40`, and the trunk lands on GE1 of an SG350-10. The switch's MAC address table shows VM addresses arriving tagged and filed into VLANs 10 and 20, the `bc:24:11` entries being Proxmox's OUI and the `a0:36:9f` one being the i350 itself on the untagged native VLAN. What remains is narrower than this paragraph claimed: a real switch carries the trunk now, and no physical host has sat on an access port, because that needs a second cable I don't have.

![The SG350-10's dynamic MAC address table: the i350 (a0:36:9f) on VLAN 1 untagged, and three Proxmox VM addresses (bc:24:11) learned on GE1 in VLANs 10 and 20, the switch confirming it receives the tags and files them correctly](screenshots/switch-mat_dyn_addr.png)

<sub><b>Fig 14.</b> <i>The SG350-10's dynamic MAC address table: the i350 (a0:36:9f) on VLAN 1 untagged, and three Proxmox VM addresses (bc:24:11) learned on GE1 in VLANs 10 and 20, the switch confirming it receives the tags and files them correctly</i></sub>

One client tested it, not a segment's worth. The rule set is written against `WORKSTATIONS subnets` rather than a single host, but only 1 machine has ever evaluated it, so I've proven the rules work and not that the segment does.

## Takeaway

> I migrated a domain controller to a new hypervisor, deployed a least-privilege firewall ruleset to control its access, and then had to diagnose why the rules weren't working at all. The diagnosis came from the firewall's packet counters, which showed 3 rules with zero bytes matched while a 4th rule carried 332 megabytes, and from a packet capture on the VLAN interface. It turned out a rule from an earlier lab session was shadowing the new one. Once I removed it, the ruleset worked exactly as intended. The proof was a Kerberos ticket cache showing 5 AES-256 tickets issued across the VLAN boundary, while RDP, ICMP, and the management interface were denied by the exact same rules. The thing I'd want an interviewer to understand is that rule counters don't lie, a rule you forget you wrote is still doing exactly what you asked it to do, and the shadowing came from my own earlier work, not from a misconfiguration of the new one.
