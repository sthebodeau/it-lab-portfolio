<sub><b>HOME LAB // PFSENSE ON PROXMOX VE</b></sub>

# Zero Rules Rewritten: Moving a Firewall Between Hypervisors

**Steven Thebodeau**

<table>
<tr><th align="left">Date</th><td>August 2, 2026</td></tr>
<tr><th align="left">Environment</th><td>Proxmox VE 9.2, pfSense CE 2.8.1-RELEASE, VMware Workstation, Linux bridges with 802.1Q VLANs, Alpine Linux live</td></tr>
<tr><th align="left">Skills</th><td>Hypervisor migration, firewall administration, 802.1Q VLAN trunking, network segmentation, configuration restore, rollback planning, out-of-band recovery</td></tr>
</table>

---

I moved my pfSense firewall from VMware Workstation onto Proxmox without rewriting a single firewall rule, and rebuilt three lab segments that used to be separate virtual networks as real 802.1Q tagged VLANs on one trunk. I locked myself out of the web interface twice along the way. Both times the way back in was a design decision I'd made before I started.

## The goal

My network segmentation lab ended with a caveat I didn't like. VMware Workstation doesn't pass 802.1Q VLAN tags, so I couldn't trunk tagged VLANs into pfSense the way you would on a real switch. I modeled each segment as its own host-only network instead. The firewall logic was identical and the writeup said so, but "tagged VLANs on a trunk is the part I'd ramp on" was still sitting there as an open gap.

Proxmox uses Linux bridges, and those do pass tags. So moving the firewall closes that gap with proof rather than leaving it as a promise.

The second reason was practical. I'm building a FreePBX phone system next, and voice belongs on its own segment. That needs a working trunk on the hypervisor where the PBX is going to live.

## The build

### Restore the config, don't convert the disk

You'll find guides for both. The disk conversion route (`qemu-img convert`, then `qm importdisk`) sounds like less work and isn't.

FreeBSD names network interfaces after their driver. The moment the virtual hardware changes underneath pfSense, every interface assignment in the config points at a device that doesn't exist. You end up reassigning at the console either way, except now you're also debugging a disk controller change on a converted image with nothing to roll back to.

pfSense keeps its entire configuration in one XML file. Rules, NAT, aliases, DHCP scopes, certificates, all of it. So a fresh install plus a config restore does the same job, on native virtual hardware, with a clean rollback the whole time.

### The topology, and the one rule that mattered

The host has a single onboard NIC, so the lab network lives entirely inside it:

```
Home router
  |
 nic0 -> vmbr0  (Proxmox management, gateway = home router)
             +-- pfSense WAN  vtnet0  (DHCP)

 vmbr1  (no physical port, VLAN aware)  = the lab trunk
             +-- pfSense LAN  vtnet1
                   +-- vtnet1.10  SERVERS       192.168.10.1/24
                   +-- vtnet1.20  WORKSTATIONS  192.168.20.1/24
                   +-- vtnet1.30  ADMIN         192.168.30.1/24
                   +-- vtnet1.40  VOICE         (built for the next lab)
```

`vmbr1` has no bridge ports at all. That's what makes it internal, and it's deliberate rather than an omission:

```
auto vmbr1
iface vmbr1 inet manual
        bridge-ports none
        bridge-stp off
        bridge-fd 0
        bridge-vlan-aware yes
        bridge-vids 2-4094
```

**Proxmox management never routes through pfSense.** The host keeps its address on `vmbr0` pointed at the home router, so a bad firewall rule can't lock me out of the hypervisor running the firewall. That's the small version of why real environments put IPMI or iDRAC on a dedicated network. It's also the only reason I recovered from both lockouts below.

One thing that cost me a minute: Proxmox VE 9 names physical NICs `nic0` rather than the `enp0s31f6` style that older releases and most guides still show.

### VM settings, from the vendor rather than a forum

I pulled the hardware config from Netgate's own Proxmox recipe. Three of these would have bitten me:

| Setting | Value | Why |
|---|---|---|
| NIC model | VirtIO | Netgate's recommendation |
| Hardware checksum offload | disabled | Required with VirtIO or traffic doesn't pass properly |
| Disk bus | VirtIO Block | Proxmox's wizard defaults to SCSI |
| Machine / BIOS | q35 / OVMF | Leave "Pre-Enroll keys" unchecked or Secure Boot blocks the installer |
| Display | SPICE | Less idle CPU, browser console still works |
| Serial port | serial0 | EFI boot is more reliable with a serial device present |
| Ballooning | off | A router has no reason to hand memory back |
| Start at boot | order 1, 60s delay | The router has to be up before anything depending on it |

The checksum offload one deserves emphasis because of how it fails. Netgate is blunt that with VirtIO it must be disabled or the VM "will not properly pass traffic." It doesn't fail cleanly. The interface comes up, gets an address, ping works, and then sustained transfers stall halfway. Every symptom points at cabling or the upstream network, and none of it is.

Also worth knowing if you're following older guides: Netgate doesn't ship a standalone pfSense CE ISO anymore. There's one Netgate Installer, you get it through the Netgate Store, and you choose the edition during install. It contacts Netgate mid-install to check Plus eligibility, so WAN has to be up at that point or you get a hang instead of an error.

### Rebuilding the segments as tagged VLANs

After the restore, all 4 interfaces defaulted to `vtnet0`, because the config referenced `em0`, `em2`, `em3`, and `em4` and this VM has `vtnet0` and `vtnet1`.

Order matters for the fix. Build the VLANs first under Interfaces > Assignments > VLANs, then assign, because you can't point an interface at a VLAN that doesn't exist yet.

My old config used a separate virtual NIC per segment. The rebuild collapses all 3 onto one trunked LAN interface as tagged VLANs, which is what a real switch port does.

**I never touched a firewall rule.** pfSense binds rules to the interface role (`lan`, `opt1`, `opt2`) rather than the device underneath it, so swapping `em2` for `vtnet1.10` left every rule intact. That abstraction is the entire reason this kind of migration works, and it's worth understanding rather than just being relieved about.

## What broke and how I fixed it

### Locked out after the restore, minutes after the thing that caused it

The web interface worked right after I restored the config, then died when I saved the interface assignments a few minutes later.

To reach the GUI at all I'd opened WAN access from the console:

```
pfSsh.php playback enableallowallwan
```

The restore then replaced the entire ruleset with my VMware rules, and that allow rule isn't in them. My browser session stayed alive on existing connection state, so nothing failed at the moment of the restore. The lockout only surfaced when the next config reload flushed the state table.

The fix was the Proxmox console, option 8 for a shell, and running the same command again.

**The lesson:** I needed a temporary rule to perform the restore, and the restore deleted the rule I was standing on. The failure landed several minutes after its own cause, so there's no obvious connection between the two. Without out-of-band access I'd have had no way back in.

That command opens the management interface to the WAN side, so it's a recovery tool and not a configuration. I closed it down to a single host on port 443 as soon as I was back in, and the plan below removes it entirely.

### Locked out again, and it wasn't what I assumed

After swapping allow-all for a narrow rule and rebooting for the checksum offload change, the interface went away again.

I spent time checking whether my WAN lease or my workstation's address had drifted, since the rule pinned both. Neither had. I'd written the rule for TCP 80 and the web interface was listening on 443. My restored config brought the VMware box's webConfigurator settings across with everything else, so the management interface moved to HTTPS while I was still writing rules for the port I assumed it was on.

**The lesson:** a rule that doesn't match looks exactly like a rule that isn't there. Adding a rule and having it fire are two different things, and I should check what a service is actually listening on rather than what I think it is. Same habit as verifying a GPO with `gpresult` instead of trusting that applying it worked.

There's a second thing underneath it. A config restore moves more than rules. It carried the management protocol and port too, and that's the kind of setting I forget is part of the config until it changes under me.

### A third one, days later

Building the admin jump box on the ADMIN segment, the client pulled a lease and then couldn't resolve anything. Address, mask, and gateway were all correct, so my first instinct was a firewall rule.

The ADMIN DHCP scope was handing out 192.168.10.10 as its DNS server. That's the domain controller, which was still sitting on the old hypervisor and had never existed on this side of the migration. The scope came across in the restore along with everything else. Changed it to 192.168.30.1 and resolution started working.

**The lesson:** that's 3 for 3. The restore wiped the WAN rule I was standing on, moved the web interface to 443 without telling me, and handed out the address of a server that wasn't here. Three is enough to stop calling it bad luck.

A config restore carries a description of the environment those settings came from, and every part of that description that referred to the old place is now wrong. Rules were the only part I checked, because rules were the part I was thinking about. The DHCP scope, the webConfigurator port, and the temporary WAN rule were every bit as much a part of that config, and all 3 of them described a machine that no longer existed.

### The test client couldn't get an address

I booted an Alpine live ISO on `vmbr1` with VLAN tag 20 to test the segmentation, and `udhcpc` just looped:

```
udhcpc: sendto: Network is down
udhcpc: read error: Network is down, reopening socket
```

I started thinking about DHCP scopes and firewall rules. The error was telling me something simpler: Alpine doesn't bring interfaces up on its own, so the link was administratively down and DHCP had nothing to send on.

```
ip link set eth0 up
udhcpc -i eth0
```

**The lesson:** "Network is down" is a link-state message. Read the layer the error is actually reporting on before climbing the stack.

### The evidence was buried under broadcast noise

With the block confirmed from the client side, the firewall log looked like it held nothing but WAN entries: `169.254.x.x -> 239.255.255.250:1900`, dropped by the link-local rule, repeating every few seconds. That's SSDP multicast discovery from devices on the home network, and there was enough of it to fill the visible page.

The WORKSTATIONS entries were logging correctly the whole time, just further down. Filtering on the client's source address finds them immediately.

**The lesson:** a firewall log full of blocked broadcast traffic hides the events you need. In production I'd stop logging the noisy default rules, or at minimum filter to the interface under test before drawing a conclusion.

## What I would do differently in production

**Version the configuration.** The whole firewall is one XML file, which is what made this migration safe. In production I'd version that file, back it up off the host on a schedule with the Auto Config Backup package, and diff it after changes so drift shows up instead of getting discovered.

**Plan the outage.** This one cost nothing. The same change against a real network needs a maintenance window, notified users, a tested rollback, and someone other than me available in case I'm the problem.

**Run a CARP pair on separate hosts.** One firewall VM is a single point of failure for DHCP, DNS, and routing at once, which is usually the least tolerable outage a small business has. And the pair has to be on different hypervisors, because a virtualized firewall inherits its host's failure domain. Two VMs on one host isn't really high availability.

**Prune the trunk.** `bridge-vids 2-4094` allows every VLAN across the trunk. Real switch configuration allows only the VLANs actually in use, so a compromise on one port can't reach segments it was never meant to see.

**Keep management out of band.** Leaving Proxmox on the home router instead of behind pfSense is the lab-scale version of a real principle, and it's the only reason I recovered twice.

## Evidence

No screenshots on this one. Nearly every capture would have been a picture of text, and command output is better for that: searchable, copyable, and nothing sneaks into frame.

Interface assignment after the rebuild, with addressing intact across the device rename:

```
WAN (wan)           -> vtnet0    -> v4/DHCP4: <wan address>
SERVERS (lan)       -> vtnet1.10 -> v4: 192.168.10.1/24
WORKSTATIONS (opt1) -> vtnet1.20 -> v4: 192.168.20.1/24
ADMIN (opt2)        -> vtnet1.30 -> v4: 192.168.30.1/24
```

A client on tagged VLAN 20 pulling an address from pfSense across the trunk:

```
udhcpc: lease of 192.168.20.50 obtained from 192.168.20.1, lease time 7200
```

Routing out works, and the segment boundary holds:

```
--- 1.1.1.1 ping statistics ---
10 packets transmitted, 10 packets received, 0% packet loss

--- 192.168.10.1 ping statistics ---
95 packets transmitted, 0 packets received, 100% packet loss
```

And the drop is attributed to my rule rather than the implicit default deny:

```
WORKSTATIONS  USER_RULE (1781987012)  192.168.20.50 -> 192.168.10.1
```

That last line is the one that matters. `USER_RULE` and `Default deny rule IPv4` are different outcomes. Default deny means the packet matched nothing at all and fell through, which only proves the traffic died. A named user rule means the rule I wrote in the segmentation lab survived a hypervisor change, a device rename from `em2` to `vtnet1.10`, and a rebuild from separate NICs onto tagged VLANs, and is still doing its job. A failed ping proves neither on its own, because it fails identically when routing is simply broken.

There's a postscript to that rule worth adding, since it arrived six days later. Tracker 1781987012 is the same rule that went on to shadow an entire least-privilege ruleset I wrote for the domain controller migration, sitting above it with `quick` set and winning outright. It took an evening to find. The rule I was pleased with here for surviving a migration was, by then, surviving a redesign that had made it redundant. That story is its own writeup.

## Honest limits

The host has one physical NIC, so WAN is virtual on the same bridge as the management address and the lab sits behind a double NAT. One pfSense VM, no CARP pair, no failover.

The trunk allows every VLAN instead of a pruned list, and `bridge-ports none` means it has no physical port at all, so these VLANs exist only inside the host. No real switch has been asked to carry the trunk yet. Both of those close when the second NIC goes in.

**Update, August 9, 2026:** both closed. The i350-T4 is in, `vmbr1` runs on `enp1s0f0` with `bridge-vids` pruned to `10 20 30 40`, and an SG350-10 carries the trunk on GE1. Its MAC address table lists VM addresses learned in VLANs 10 and 20 on that port, which is the switch confirming it both receives the tags and classifies them.

The segmentation test here used a live-ISO client against the pfSense SERVERS interface address rather than a real domain controller, because the domain controller was still on the old hypervisor when I finished. I redid it properly six days later with a migrated domain controller and a domain-joined Windows client authenticating across the boundary, which is a separate writeup.

WAN-side management access was still open when I finished this session, narrowed to a single source host on 443. I removed it entirely on August 6, 2026 once the admin jump box was running on the ADMIN segment, and verified it from both directions: my workstation on the home network can no longer reach the web interface, and the jump box can.

## Takeaway

> I moved a running firewall between hypervisors by restoring its configuration rather than converting its disk, which meant the migration was reversible at every step and no firewall rule had to be rewritten. The interesting part was the two lockouts. Both came from the same mistake, assuming a rule worked rather than confirming it fired, and both were recoverable only because I'd decided up front that the hypervisor's management address would never route through the firewall it hosts. The thing I'd want someone to take from this is the difference between a packet dropped by `USER_RULE` and one dropped by the default deny: they look identical from the client, and only one of them proves your ruleset survived.
