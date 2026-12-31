<sub><b>HOME LAB // ROUTING, FIREWALLS &amp; SEGMENTATION</b></sub>

# Network Segmentation with pfSense

**Steven Thebodeau**

<table>
<tr><th align="left">Date</th><td>June 2026</td></tr>
<tr><th align="left">Environment</th><td>pfSense 2.8.1, VMware host-only networks, Windows DHCP/DNS</td></tr>
<tr><th align="left">Skills</th><td>Router-on-a-stick, inter-segment firewall rules, default-deny, log-verified policy</td></tr>
</table>

---

Using pfSense as a router-on-a-stick to carve three isolated segments, writing inter-segment firewall rules, and proving that a workstation cannot reach the domain controller while an admin segment can, with the firewall log attributing every drop to the rule I wrote.

## The goal

Rather than read about VLANs, I built a segmentation lab to prove the theory on real traffic. Three segments behind pfSense, SERVERS (`192.168.10.0/24`), WORKSTATIONS (`192.168.20.0/24`), and ADMIN (`192.168.30.0/24`), with rules that keep a workstation off the domain controller while letting an admin jump box reach everything.

## The build

Each segment is its own VMware host-only network (VMnet2/3/4) with pfSense holding a NIC on each: LAN/em2 = SERVERS, OPT1/em3 = WORKSTATIONS, OPT2/em4 = ADMIN. Host-only networks do not pass 802.1Q tags, so one network per segment is the equivalent of one access VLAN per segment; on real gear this would be tagged VLANs on a trunk. I am being straight about that rather than calling it something it is not.

**Update, August 2026:** that caveat held for about 6 weeks. The lab has since moved to Proxmox, where these three segments run as real 802.1Q VLANs tagged on a Linux bridge trunk. The rule set below came across the move unchanged, tracker IDs and all.

I addressed and enabled the two new interfaces (OPT1 `192.168.20.1/24`, OPT2 `192.168.30.1/24`, gateway None on both since they are local segments, not uplinks), stood up a DHCP scope on each, and set the one option that matters: **DNS server to 192.168.10.10, the DC, not pfSense**, so domain clients on those segments still resolve `lab.local`.

The firewall rules are the actual lab. They live per-interface, are evaluated on traffic entering that interface, top-down, first match wins. On WORKSTATIONS, in order:

- **Block** source WORKSTATIONS subnet, destination SERVERS subnet, log on
- **Block** source WORKSTATIONS subnet, destination ADMIN subnet, log on
- **Pass** source WORKSTATIONS subnet, destination any (internet-only, once the two blocks above catch the internal nets)

ADMIN got a single allow-all (source ADMIN subnet to any): it is the jump zone, so it reaches everything. As a closing step I took pfSense off its default `admin`/`pfsense` credentials, because a segmentation box still running default creds is its own hole.

## What broke and how I fixed it

I expected the classic rule-order trap, a block rule sitting below an allow so it never fires. I hit something better: two defaults that made the Pass rule at the top fail to pass anything. From Client02 on WORKSTATIONS, every ping timed out, including the ping to its own gateway `192.168.20.1`, which made no sense if the top rule was a working allow.

I pulled up the WORKSTATIONS rules and found two defaults I had not changed:

- **Protocol was TCP.** pfSense defaults a new rule's protocol to TCP, and ICMP is not TCP, so my "allow" never matched a ping. That is why even the gateway ping died.
- **Source and destination were "address," not "subnet."** "WORKSTATIONS address" means only the interface IP `.20.1`, not the `.20.0/24` network, so the rules could never match Client02 at `.20.50`. I had written rules about a single IP, not the segment.

I fixed both: protocol to Any, and source/destination to the **subnets**, not the interface address. The gateway, then the DC, then everything I expected to reach started replying.

A third, quieter one followed. After I reordered the block rules above the Pass, the firewall log showed WORKSTATIONS-to-DC traffic being dropped by the **Default deny rule** at the very bottom, not by my named block rule. That works, but it does not prove my rule did anything; the traffic was just falling all the way through and dying at the implicit deny. The cause was the same address-vs-subnet bug still living on the block rules' destination. Once those destinations were also set to the SERVERS and ADMIN **subnets**, my explicit rule became the first match, and the log now attributes every drop to `USER_RULE` on the WORKSTATIONS interface. That is the difference between "traffic happened to stop" and "the policy I wrote stopped it."

**Update, August 2026:** the rule that earned that log line is tracker 1781987012, and it turned out to have a longer life than this lab. It came through a hypervisor migration intact, ID and all, and I quoted it in that writeup as evidence that a config restore carries more than you remember.

Then it spent an evening beating a least-privilege AD rule set I wrote for this same WORKSTATIONS interface. It sat above the new rules with `quick` set, won every match, and left all three of them reading 0 bytes while I went looking for a routing problem. The answer was a rule ID in `pfctl -vvsr`, which is this lab's lesson arriving from the other side: knowing which rule matched is the whole job.

## What I would do differently in production

The blanket block of WORKSTATIONS to SERVERS is the clean teaching version, but it would break a real domain, because workstations legitimately need the DC to authenticate. In production I would not deny all of it. I would allow the specific AD service ports a workstation actually needs, DNS (53), Kerberos (88), LDAP (389/636), and SMB (445) for SYSVOL and Group Policy, while still blocking the management plane: RDP (3389), WinRM, and admin shares. That keeps the domain working while closing the lateral-movement path, which is the real point of segmenting. pfSense is doing the routing here rather than a managed switch, so the switching CLI is the piece I am ramping on with Network+.

**Update, August 2026:** I built it. The domain controller runs on Proxmox on VLAN 10 now, with a client on VLAN 20, and the WORKSTATIONS rules pass exactly this to the DC and nothing else:

```
AD_TCP   53 88 135 389 445 464 3268 38901:38902
AD_UDP   53 88 123 389 464
```

The last two TCP ports are the ones I did not see coming in June. AD's RPC services answer on a random high port out of a 16,384-port ephemeral range, which makes a least-privilege rule impossible to write. Pinning NTDS to 38901 and Netlogon to 38902 in the registry collapses that range into 2 entries in an alias.

UDP 123 is the one I would have forgotten. Domain members sync time from the DC, Kerberos gives up after 5 minutes of skew, and the failure that follows gives you no hint that a clock is involved.

The client is domain joined and pulling Group Policy across the boundary. RDP, ICMP, and the pfSense web interface all fail from it, every drop logged against my rule. The evidence I liked best was `klist` on the client: 2 ticket-granting tickets and 3 service tickets, `ldap/` and `cifs/` among them, all AES-256, every one issued by a KDC on the other segment through the ports above.

One correction to my June self. I wrote LDAP as 389/636 and only opened 389, because LDAPS needs a server certificate from the internal CA and I have not issued one yet. Still on the list.

## Evidence

![Client02 on WORKSTATIONS pulling a correct lease: 192.168.20.50, gateway .20.1, DNS pointed at the DC (192.168.10.10), suffix lab.local.](screenshots/client02-vmnet3-lease.png)

<sub><b>Fig 1.</b> <i>Client02 on WORKSTATIONS pulling a correct lease: 192.168.20.50, gateway .20.1, DNS pointed at the DC (192.168.10.10), suffix lab.local.</i></sub>

![The bug: every ping times out, including the local gateway .20.1, which told me the top rule was not matching at all rather than just blocking the DC.](screenshots/client02-vmnet3-ping-test.png)

<sub><b>Fig 2.</b> <i>The bug: every ping times out, including the local gateway .20.1, which told me the top rule was not matching at all rather than just blocking the DC.</i></sub>

![The buggy rules: protocol "IPv4 TCP" on all three (does not match ICMP), and source/destination set to "address" (the interface IP only) instead of the subnet.](screenshots/workstations-rules-before.png)

<sub><b>Fig 3.</b> <i>The buggy rules: protocol "IPv4 TCP" on all three (does not match ICMP), and source/destination set to "address" (the interface IP only) instead of the subnet.</i></sub>

![The corrected rules: protocol any, source WORKSTATIONS subnets, destinations SERVERS and ADMIN subnets, the two blocks above the pass.](screenshots/workstations-rules-after.png)

<sub><b>Fig 4.</b> <i>The corrected rules: protocol any, source WORKSTATIONS subnets, destinations SERVERS and ADMIN subnets, the two blocks above the pass.</i></sub>

![Clean baseline after the fix: gateway .20.1, pfSense .10.1, and the DC .10.10 all reply, the DC at TTL=127 (one hop through pfSense, so traffic really is routing).](screenshots/client02-vmnet3-ping-test-pass.png)

<sub><b>Fig 5.</b> <i>Clean baseline after the fix: gateway .20.1, pfSense .10.1, and the DC .10.10 all reply, the DC at TTL=127 (one hop through pfSense, so traffic really is routing).</i></sub>

![Segmentation working from WORKSTATIONS: ping to the DC times out, ping to 8.8.8.8 replies, and google.com fails to resolve because DNS lives on the now-unreachable DC. All three are exactly the expected behavior.](screenshots/client02-vmnet3-dc-dns-ping-fail.png)

<sub><b>Fig 6.</b> <i>Segmentation working from WORKSTATIONS: ping to the DC times out, ping to 8.8.8.8 replies, and google.com fails to resolve because DNS lives on the now-unreachable DC. All three are exactly the expected behavior.</i></sub>

![The firewall log proving my rule fired: WORKSTATIONS interface, source 192.168.20.50 to 192.168.10.10, blocked, attributed to `USER_RULE` (not the default deny). The repeats on different ports are the client's DNS retries against the DC, all denied.](screenshots/pfsense-firewall-logs-block.png)

<sub><b>Fig 7.</b> <i>The firewall log proving my rule fired: WORKSTATIONS interface, source 192.168.20.50 to 192.168.10.10, blocked, attributed to `USER_RULE` (not the default deny). The repeats on different ports are the client's DNS retries against the DC, all denied.</i></sub>

![The contrast that completes the story: the same Client02 moved to ADMIN pulls 192.168.30.50 and the ping to the same DC now succeeds, TTL=127. Only the segment changed, which isolates the firewall policy as the one thing deciding access.](screenshots/client02-vmnet4-admin-ping-pass.png)

<sub><b>Fig 8.</b> <i>The contrast that completes the story: the same Client02 moved to ADMIN pulls 192.168.30.50 and the ping to the same DC now succeeds, TTL=127. Only the segment changed, which isolates the firewall policy as the one thing deciding access.</i></sub>

![The ADMIN rule that allows it: a single pass from ADMIN subnets to any, the jump zone.](screenshots/admins-rules.png)

<sub><b>Fig 9.</b> <i>The ADMIN rule that allows it: a single pass from ADMIN subnets to any, the jump zone.</i></sub>

## Takeaway

> I proved segmentation by moving one client between segments: from the workstation segment the ping to the DC times out and the firewall log shows my rule dropping it; from the admin segment the same ping to the same DC succeeds. When I ran this, the segments were VMware host-only networks, which carry no 802.1Q tags, so each one was the equivalent of an access VLAN. They are tagged VLANs on a Proxmox bridge now and the rules moved over without a rewrite, which is the argument for learning the firewall logic before the switching CLI. And the real-world wrinkle I learned is you cannot blanket-block a workstation from the DC, you allow the AD ports and block the management plane instead. I went and did that in August.
