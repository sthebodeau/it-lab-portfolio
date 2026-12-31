<sub><b>HOME LAB // WINDOWS SERVER 2022 &amp; ACTIVE DIRECTORY</b></sub>

# Break-Glass Recovery of a Locked-Out Domain Controller

**Steven Thebodeau**

<table>
<tr><th align="left">Date</th><td>June 2026</td></tr>
<tr><th align="left">Environment</th><td>Windows Server 2022, WinPE, diskpart, ntdsutil, takeown/icacls</td></tr>
<tr><th align="left">Skills</th><td>Offline recovery, DSRM password reset, privileged-access cleanup, hardening reflection</td></tr>
</table>

---

Recovering administrative access to a locked-out Windows Server domain controller from an offline boot environment, resetting the domain Administrator and DSRM passwords, then reverting the recovery method so the box was not left in a weakened state.

## The goal

I had locked myself out of a domain controller. The goal was a controlled break-glass recovery: get back in without rebuilding, reset the credentials I needed, and, just as important, undo the recovery technique afterward so the DC was not left less secure than I found it. This is a documented recovery procedure, and the same technique is a known persistence attack, so the cleanup is the point.

## The build

Booted the DC into a recovery / WinPE environment and used `diskpart` to identify the OS volume. The Windows install was not on the volume labeled `DataVolume`; it was the NTFS partition grouped on the same disk as the EFI System Partition (100 MB FAT32) and the hidden recovery partition (524 MB). That EFI + OS + recovery grouping is the tell.

```
diskpart
  list disk
  list volume        :: find the OS partition by the EFI + recovery grouping
  exit
dir W:\Windows       :: confirm the OS volume before touching anything
```

Then the accessibility-binary swap, to get a SYSTEM shell at the logon screen. On a domain controller, `net user` writes directly to Active Directory, so this resets the actual domain account:

```
copy W:\Windows\System32\utilman.exe W:\Windows\System32\utilman.exe.bak
copy /y W:\Windows\System32\cmd.exe W:\Windows\System32\utilman.exe
:: reboot normally, click Ease of Access at the logon screen for a SYSTEM cmd, then:
net user Administrator <newpassword>
ntdsutil "set dsrm password"
```

The DSRM password is a separate, local-only account used for Directory Services Restore Mode, not the domain admin, so I reset both while I had the access.

## What broke and how I fixed it

Restoring the original `utilman.exe` from an elevated prompt failed with **Access Denied**. The cause: the file is owned by **TrustedInstaller**, so even an elevated Administrator lacks write rights by default. The fix was to take ownership, grant rights, then restore the genuine binary:

```
takeown /f C:\Windows\System32\utilman.exe
icacls C:\Windows\System32\utilman.exe /grant Administrators:F
copy /y C:\Windows\System32\utilman.exe.bak C:\Windows\System32\utilman.exe
```

Then I cleaned up so the DC was not left less hardened than I found it: handed ownership back to TrustedInstaller, removed the rights I had granted, and deleted the backup, after verifying the restored binary was the genuine Utility Manager (by size and version, not the `cmd.exe` copy):

```
icacls C:\Windows\System32\utilman.exe /setowner "NT SERVICE\TrustedInstaller"
icacls C:\Windows\System32\utilman.exe /remove Administrators
del C:\Windows\System32\utilman.exe.bak
```

The cleanup is the difference between a recovery and an intrusion. Leaving a `cmd.exe` renamed as `utilman.exe` on a DC would be a permanent SYSTEM backdoor reachable from the logon screen, so reverting it fully and restoring the original ownership is the part that matters most.

## What I would do differently in production

The real lesson is the door I walked through: I could edit `System32` offline because the disk was not encrypted. In production a DC should have **BitLocker** so it cannot be modified from an offline boot, which closes this entire path. I would also store the domain-admin and DSRM credentials as a documented break-glass procedure in a vault, enable object-access auditing on the accessibility binaries (`utilman.exe`, `sethc.exe`, and the rest), and pilot WDAC or AppLocker so a swapped binary running from the logon screen is blocked or at least logged. Finally I would record the maintenance in the change log, so the offline edit and SYSTEM console logon are not later mistaken for an intrusion.

## A note on evidence

This recovery was done live, under pressure, and I moved on before capturing screenshots. I am noting that honestly rather than reconstructing images after the fact. The lesson stuck for every lab that followed: capture the `diskpart` layout, the restored binary's properties, and the `icacls` output before closing out, because evidence is what separates "I did this" from "I can prove I did this." Every other lab I document is fully screenshotted for that reason.

## Takeaway

> I recovered a locked-out domain controller: booted offline, found the OS volume from the partition layout, used the accessibility-binary swap to get a SYSTEM shell, and reset both the domain admin and the DSRM password. The part I am proud of is the cleanup, because that swap is also an attack technique, so I restored the original binary, handed ownership back to TrustedInstaller, and removed the backup. It also taught me why a real DC needs BitLocker, since the only reason any of it worked was that the disk was not encrypted.
