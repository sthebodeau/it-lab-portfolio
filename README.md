# IT Lab Portfolio

Hands-on labs, documented the way I actually ran them. Every writeup covers the goal, the build, what broke and how I fixed it, and what I would do differently in production. The "what broke" sections are the point: a lab where nothing went wrong is a lab that taught nothing, and the debugging is what I would talk about in an interview.

The environment is a Windows Server 2022 / Active Directory domain behind pfSense, running on a Proxmox VE host with 802.1Q VLANs, plus a live Microsoft 365 Business Premium tenant with Entra ID P1 and a hardened AlmaLinux 10 VPS running GLPI. The first eight labs were built on VMware and say so where it matters; labs 9 and 10 are the move off it. Everything is evidenced with screenshots or command output captured during the build, not reconstructed afterward.

## The labs

I built these between June and December 2026. The repository was published in one push in December 2026, so the commit dates show when each page was uploaded, not when the lab was done. Each page carries its own date.

| # | Lab | Built | What it proves |
|---|-----|-------|----------------|
| 1 | [Active Directory Hardening with Group Policy](01-active-directory-hardening-with-group-policy/) | June 2026 | Tiered admin model, password and lockout policy pushed by GPO and verified in force with `net accounts` and `gpresult`, logon auditing with live 4624/4625 events |
| 2 | [Network Segmentation with pfSense](02-network-segmentation-with-pfsense/) | June 2026 | Router-on-a-stick across three segments, inter-segment firewall rules, drops attributed to the rule I wrote in the firewall log, not the default deny |
| 3 | [Domain Controller Backup and DR Restore](03-domain-controller-backup-and-dr-restore/) | June 2026 | System-state backup, AD Recycle Bin recovery, and a full DSRM authoritative restore of a deleted OU, proven by a mapped drive that vanished and came back |
| 4 | [Break-Glass Recovery of a Locked-Out DC](04-break-glass-dc-recovery/) | June 2026 | Offline recovery of a domain controller, DSRM and domain admin password reset, and the cleanup that separates a recovery from an intrusion |
| 5 | [Mapping the Lab to NIST 800-171](05-mapping-the-lab-to-nist-800-171/) | June 2026 | Every configuration above named by the control family it satisfies, plus where 800-171 ends and 800-53 begins |
| 6 | [Entra ID Self-Service Password Reset](06-entra-id-self-service-password-reset/) | June 2026 | SSPR scoped to a pilot group on a live tenant, two-method verification, the whole reset captured in the audit log |
| 7 | [GLPI Service Desk on AlmaLinux](07-glpi-service-desk-on-almalinux/) | June 2026 | Self-managed LAMP build under enforcing SELinux: service catalog, Entra ID SAML SSO, OAuth2 email-to-ticket, and outbound mail diagnosed past a provider SMTP block |
| 8 | [GLPI Multi-Tenant MSP](08-glpi-multi-tenant-msp/) | July 2026 | One instance, four isolated client entities, per-client SLAs and internal OLA escalation, 815 objects provisioned by idempotent scripts against a half-documented API |
| 9 | [Moving a Firewall Between Hypervisors](09-pfsense-vmware-to-proxmox/) | August 2026 | A live pfSense moved onto Proxmox with the segments rebuilt as tagged 802.1Q VLANs on a Linux bridge, every rule preserved through the config restore with its tracker ID intact, and the out-of-band path back in when the restore carried over a rule that locked me out |
| 10 | [Diagnosing a Shadowing Firewall Rule](10-dc-to-proxmox-and-ad-segmentation/) | August 2026 | Least-privilege AD segmentation across VLANs: RPC pinned to 2 static ports so the rule set could be written at all, cross-VLAN Kerberos proven by the client's ticket cache rather than a ping, and an inherited `quick` rule found sitting above the whole set while it read 0 bytes |
| 11 | [Device Compliance and Conditional Access with Intune](11-intune-device-compliance-and-conditional-access/) | December 2026 | Intune compliance on one laptop, a custom PowerShell check that caught Defender tamper protection off, the 24-hour reporting gap read from the agent log, three Conditional Access policies staged in report-only with two now enforced, attack surface reduction rules in audit, and Windows LAPS after catching it managing the wrong account |

## Honest limits

These are lab environments. The M365 tenant is live but the only users are test accounts I created for the labs. The MSP build's ticket history is synthetic and the writeup says so where it matters, including a report number that only makes sense once you know the data is seeded. Where a lab simulates something rather than running it for real (one DC instead of a replicating pair, one client standing in for a whole segment), the writeup names that directly instead of letting the title imply more than I built. The segments are real 802.1Q VLANs now, trunked from the host to a managed switch that receives the tags and classifies them correctly, though no physical host has sat on an access port yet. Labs 1 through 8 were built before that move, and where one of them made a claim the move retired, it carries a dated note saying so. Lab 11 manages one device, my own laptop, and only two of its three Conditional Access policies are enforced. The compliant-device policy is still in report-only.
