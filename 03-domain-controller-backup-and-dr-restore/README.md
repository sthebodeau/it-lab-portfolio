<sub><b>HOME LAB // WINDOWS SERVER 2022 &amp; ACTIVE DIRECTORY</b></sub>

# Domain Controller Backup and Disaster-Recovery Restore

**Steven Thebodeau**

<table>
<tr><th align="left">Date</th><td>June 2026</td></tr>
<tr><th align="left">Environment</th><td>Windows Server 2022, Windows Server Backup, AD Recycle Bin, DSRM, ntdsutil</td></tr>
<tr><th align="left">Skills</th><td>System-state backup, object-level recovery, authoritative restore, dcdiag validation</td></tr>
</table>

---

A full disaster-recovery drill on a domain controller, not just a backup but an actual restore, proving both recovery paths: AD Recycle Bin for everyday deleted objects, and a DSRM authoritative restore from a system-state backup for a lost OU. The visible payoff: a department's mapped drive vanished with its OU and came back with the restore.

## The goal

A backup you have never restored is a hope, not a recovery plan. The goal was to exercise both real recovery paths on the domain controller end to end: the light path for the common "someone deleted an object" ticket, and the heavy path for a genuine disaster where an entire chunk of the directory is gone.

## The build

Safety nets first, because they are the point of a DR drill: a VMware snapshot (`pre-Lab2-DR-drill`) to roll back to if a restore went sideways, and a second disk brought online as `E:`, since Windows Server Backup will not write to the same volume it is protecting.

### Part A: the backup

System state holds Active Directory, the registry, and SYSVOL, so `-allCritical -systemState` is the combination that can actually rebuild a DC:

```
wbadmin start backup -backupTarget:E: -include:C: -allCritical -systemState -quiet
wbadmin get versions
```

That gave me the version identifier I needed for the restore: **06/21/2026-13:02**. A version id you did not write down is a backup you cannot restore.

### Part B: the light path

Enabled the AD Recycle Bin (one-time, irreversible, and it has to be on before the delete to recover attributes), then deleted and recovered a user:

```
Enable-ADOptionalFeature 'Recycle Bin Feature' -Scope ForestOrConfigurationSet -Target 'lab.local'
Remove-ADUser -Identity "steven.tech" -Confirm:$false
Get-ADObject -Filter 'SamAccountName -eq "steven.tech"' -IncludeDeletedObjects | Restore-ADObject
```

The user came back with the **same SID** and original DN, which is the whole reason the Recycle Bin beats delete-and-recreate: nothing that referenced the old object breaks.

### Part C: the real disaster

First I verified the known-good state was actually in the backup (`it_tech` was already in `GG_IT_Users` and the drive-mapping GPO was linked to `OU=IT`, all predating the backup), then deleted the whole IT department OU. OUs carry accidental-deletion protection, so that comes off first:

```
Get-ADObject -SearchBase "OU=IT,OU=Departments,DC=lab,DC=local" -Filter * |
  Set-ADObject -ProtectedFromAccidentalDeletion $false
Remove-ADOrganizationalUnit -Identity "OU=IT,OU=Departments,DC=lab,DC=local" -Recursive -Confirm:$false
```

Then the restore. Reboot into Directory Services Restore Mode, recover system state, and mark the subtree authoritative. Setting `safeboot dsrepair` keeps every reboot in DSRM until I clear it, so the recovery's own auto-restart lands back in DSRM instead of booting a half-restored DC normally:

```
bcdedit /set safeboot dsrepair
shutdown /r /t 0
:: sign in as .\Administrator with the DSRM password, then:
wbadmin start systemstaterecovery -version:06/21/2026-13:02 -quiet
ntdsutil
  activate instance ntds
  authoritative restore
  restore subtree "OU=IT,OU=Departments,DC=lab,DC=local"
  quit
  quit
bcdedit /deletevalue safeboot
shutdown /r /t 0
```

`ntdsutil` reported **7 records updated** and wrote two files: an objects list and, the important one, the back-link LDIF that restores the group-membership links so `it_tech` and `it_admin` land back in `GG_IT_Users`.

Why authoritative matters: on a single DC the system-state recovery alone already brings the objects back, but marking the restore authoritative bumps the version numbers so the restored objects win replication against any other DC that still thinks they were deleted. In a real multi-DC domain, skipping that step means replication just re-deletes everything you restored.

## What broke and how I fixed it

After the restore, `dcdiag` came back reporting **two** failed tests, `DFSREvent` and `SystemLog`, with a wall of red: NTDS, DNS, Kdc, DFSR, and IsmServ all logging "depends on the NTDS service which failed to start," WinRM not listening, DNS name resolution timing out. The first read is that the restore broke the domain controller.

It had not. The key is that those two tests are a different kind from the rest: they do not probe live directory state, they just scrape the event logs for errors in the last 24 hours. The timestamps gave it away. The flagged events were all logged across the DSRM / Safe Boot windows (08:01, 08:14, then 08:40 to 08:57), the boot cycles during the restore. In DSRM, NTDS deliberately does not run as a normal service, so everything that depends on it logs a startup failure, and networking services that are off in Safe Boot log their own errors. Stale boot-time events, not live faults.

The proof that AD was actually healthy: every test that checks live state passed, Connectivity, Advertising, NetLogons, ObjectsReplicated, Replications, RidManager, Services, KnowsOfRoleHolders, VerifyReferences, the partition CrossRefValidation checks across Schema, Configuration, and the domain, plus LocatorCheck and Intersite. And the end-to-end behavior worked: `it_tech` authenticated and pulled its SYSVOL-delivered mapped drive. Both flagged tests clear on their own once the box runs normally and the 24-hour error window ages out.

The fix was reading the output and understanding what it meant instead of panicking at a red line and reverting to the snapshot. When a tool says "failed," find out what actually failed before reacting.

One expected side effect worth naming: the system-state recovery rolled the entire directory back to the 13:02 backup, which undid the Recycle Bin enablement I had done after that backup. That is inherent to a point-in-time restore, a rollback of the whole directory rather than a surgical undo, not a bug. I simply re-ran `Enable-ADOptionalFeature` afterward.

## What I would do differently in production

This drill is one copy on one disk inside the same VM, which is fine for practice but is not a backup strategy. In production I follow 3-2-1: at least three copies, on two media, with one off-site or immutable, because a backup sitting next to the server dies in the same fire as the server. I would schedule the backups and, the part that matters most, schedule the restore tests too. I would store the DSRM and domain-admin credentials as a documented break-glass procedure in a vault, since you only need them on your worst day. With the Recycle Bin on, I would use the light path for the common deleted-object ticket and reserve the DSRM authoritative restore for genuine corruption or a bad deletion that already replicated out. I would also point the PDC emulator at an external NTP source and forward the DC's event logs off-box, so post-incident analysis does not depend on the machine I just had to restore.

## Evidence

![The safety net first: the VMware snapshot taken before anything destructive.](screenshots/vmware-initial-backup.png)

<sub><b>Fig 1.</b> <i>The safety net first: the VMware snapshot taken before anything destructive.</i></sub>

![Part A: the full `-allCritical -systemState` backup completing to `E:`.](screenshots/wbadmin-backup-initial.png)

<sub><b>Fig 2.</b> <i>Part A: the full `-allCritical -systemState` backup completing to `E:`.</i></sub>

![The recorded version identifier 06/21/2026-13:02, with System State confirmed in the image.](screenshots/wbadmin-get-versions.png)

<sub><b>Fig 3.</b> <i>The recorded version identifier 06/21/2026-13:02, with System State confirmed in the image.</i></sub>

![Part B: the AD Recycle Bin enabled, with a populated `EnabledScopes`.](screenshots/ad-ps-recycle-bin.png)

<sub><b>Fig 4.</b> <i>Part B: the AD Recycle Bin enabled, with a populated `EnabledScopes`.</i></sub>

![The everyday case in one arc: `steven.tech` deleted, then restored to the same DN and same SID.](screenshots/recycle-bin-restore.png)

<sub><b>Fig 5.</b> <i>The everyday case in one arc: `steven.tech` deleted, then restored to the same DN and same SID.</i></sub>

![Part C "before": `it_tech` logged into Client02 with the Department (I:) drive mapped, the thing we are about to lose.](screenshots/before-it_tech-drive-mapped.jpg)

<sub><b>Fig 6.</b> <i>Part C "before": `it_tech` logged into Client02 with the Department (I:) drive mapped, the thing we are about to lose.</i></sub>

![The break: clearing accidental-deletion protection and deleting the whole `OU=IT` subtree.](screenshots/ad-ps-it_ou-deletion.png)

<sub><b>Fig 7.</b> <i>The break: clearing accidental-deletion protection and deleting the whole `OU=IT` subtree.</i></sub>

![Proof it is gone: both the user and the OU return not-found.](screenshots/ad-it-ou-deleted.png)

<sub><b>Fig 8.</b> <i>Proof it is gone: both the user and the OU return not-found.</i></sub>

![The break from the client side: `it_tech` can no longer log into Client02 because the account no longer exists.](screenshots/client02-it_tech-login-fail.jpg)

<sub><b>Fig 9.</b> <i>The break from the client side: `it_tech` can no longer log into Client02 because the account no longer exists.</i></sub>

![The system-state recovery completing in DSRM.](screenshots/wbadmin-systemstate-recovery-complete.png)

<sub><b>Fig 10.</b> <i>The system-state recovery completing in DSRM.</i></sub>

![The authoritative restore: 7 records updated, the back-link LDIF written, completed successfully.](screenshots/ntdsutil-auth-restore.png)

<sub><b>Fig 11.</b> <i>The authoritative restore: 7 records updated, the back-link LDIF written, completed successfully.</i></sub>

![One of the two event-log-scraping failures, showing the stale DSRM-window events being flagged (note the Safe-Boot-window timestamps).](screenshots/dc-diag.png)

<sub><b>Fig 12.</b> <i>One of the two event-log-scraping failures, showing the stale DSRM-window events being flagged (note the Safe-Boot-window timestamps).</i></sub>

![The same `dcdiag` run passing every test that checks live directory state (CrossRefValidation, LocatorCheck, Intersite, VerifyReferences).](screenshots/dcdiag-clean-end.png)

<sub><b>Fig 13.</b> <i>The same `dcdiag` run passing every test that checks live directory state (CrossRefValidation, LocatorCheck, Intersite, VerifyReferences).</i></sub>

![The objects back: `OU=IT` and `it_tech` present, and `GG_IT_Users` membership re-established by the back-link LDIF.](screenshots/ad-it_tech-restored.png)

<sub><b>Fig 14.</b> <i>The objects back: `OU=IT` and `it_tech` present, and `GG_IT_Users` membership re-established by the back-link LDIF.</i></sub>

![The payoff: `it_tech` logs into Client02 again and the Department (I:) drive has re-mapped. The recovery is proven end to end, not just in the directory.](screenshots/after-it_tech-drive-mapped.jpg)

<sub><b>Fig 15.</b> <i>The payoff: `it_tech` logs into Client02 again and the Department (I:) drive has re-mapped. The recovery is proven end to end, not just in the directory.</i></sub>

## Takeaway

> I deleted an entire department OU and brought it back from a system-state backup with an authoritative restore, proving it the visible way: a user's mapped drive disappeared with the OU and returned with the recovery. The part I am proudest of is that `dcdiag` showed two red tests and I read them instead of reverting, because they only scraped the event log from the Safe-Boot window where NTDS does not run, and every live-state test passed. You learn to read a restore's output on a calm Saturday, not during the outage.
