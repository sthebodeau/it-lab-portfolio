<sub><b>HOME LAB // WINDOWS SERVER 2022 &amp; ACTIVE DIRECTORY</b></sub>

# Active Directory Hardening with Group Policy

**Steven Thebodeau**

<table>
<tr><th align="left">Date</th><td>June 2026</td></tr>
<tr><th align="left">Environment</th><td>Windows Server 2022, Active Directory, Group Policy, PowerShell</td></tr>
<tr><th align="left">Skills</th><td>Tiered admin model, password and lockout policy, audit logging, GPO verification</td></tr>
</table>

---

Hardening an existing `lab.local` domain: a tiered admin model, a password and lockout policy pushed by Group Policy and then verified in force, workstation lockdown, and logon auditing with a real event trail.

## The goal

I had already built `lab.local` on Windows Server 2022 with an AGDLP model, role groups scoped down to domain-local permissions. The goal here was to harden it the way a real environment should be: stop doing daily work as a domain admin, enforce a strong password and lockout policy and prove it actually applied, lock down workstations, and turn on auditing so there is a trail to read after the fact.

## The build

First the tiered accounts and the two OUs Group Policy needs. You can link a GPO to an OU but not to the default `Computers` container, so the workstations need a real OU to live in.

```
New-ADOrganizationalUnit -Name "Admin Accounts" -Path "DC=lab,DC=local"
New-ADOrganizationalUnit -Name "Workstations"   -Path "DC=lab,DC=local"
New-ADUser -Name "steven.tech"  -SamAccountName "steven.tech"  -Path "OU=Users,OU=IT,OU=Departments,DC=lab,DC=local" -AccountPassword (Read-Host -AsSecureString) -Enabled $true
New-ADUser -Name "steven.admin" -SamAccountName "steven.admin" -Path "OU=Admin Accounts,DC=lab,DC=local" -AccountPassword (Read-Host -AsSecureString) -Enabled $true
Add-ADGroupMember -Identity "Domain Admins" -Members "steven.admin"
```

The point of the split is that daily work runs as `steven.tech`, a standard user, and I only elevate to `steven.admin` for admin tasks. A phished standard account does not hand over the domain.

Password and lockout policy go in the Default Domain Policy, because account policy has to be set at the domain root to apply to domain accounts, not on a child OU: minimum length 14, complexity enabled, max age 90, history 24, lockout threshold 5, lockout duration 15, reset window 15. Then I did not trust the GPO editor, I confirmed it landed on the DC:

```
gpupdate /force
net accounts
```

`net accounts` reported length 14, history 24, threshold 5, duration 15, role PRIMARY, which is the policy actually in force, not just what the editor claims to have set.

A workstation lockdown GPO went on the `Workstations` OU. I moved the test client into that OU and proved the policy reached it rather than assuming:

```
Move-ADObject -Identity "CN=CLIENT02,CN=Computers,DC=lab,DC=local" -TargetPath "OU=Workstations,DC=lab,DC=local"
# on Client02:
gpupdate /force      # then reboot
gpresult /r          # "Workstation Lockdown" listed under Applied Group Policy Objects
gpresult /h C:\gpreport.html
```

Then audit logging through Advanced Audit Policy (Credential Validation, Logon, and User Account Management, all Success and Failure), again verified live on the box:

```
auditpol /get /category:"Logon/Logoff","Account Logon","Account Management"
```

## What broke and how I fixed it

Two real snags, both more useful than the scripted ones.

First, creating `steven.admin` failed with "The password does not meet the length, complexity, or history requirement of the domain." That was the default domain policy catching me before I had even set the 14-character rule. The trap is that `New-ADUser` is not atomic: it had already created the account object before the password set failed, so re-running it threw "The specified account already exists," and the stub it left behind was disabled with no usable password. The fix was to repair the existing object, not delete and recreate:

```
Set-ADAccountPassword -Identity steven.admin -Reset -NewPassword (Read-Host -AsSecureString)
Enable-ADAccount -Identity steven.admin
```

Second, the screen-lock GPO showed nothing applying. The screen-saver settings I first reached for (enable screen saver, password protect, timeout) live under **User Configuration**, but the GPO was linked to an OU holding a **computer** object, so without loopback processing they would never apply. Rather than turn on loopback, I switched to the correct machine-side control:

```
Computer Configuration > Windows Settings > Security Settings > Local Policies
  > Security Options > Interactive logon: Machine inactivity limit = 900
```

Same intent, auto-lock after 15 minutes idle, but it applies cleanly to a computer object and maps straight to the NIST 800-171 session-lock control. The lesson: know which half of the GPO tree a setting lives in and match it to whether the OU holds users or computers.

Finally I confirmed lockout end to end on purpose. I failed `steven.tech`'s login enough times to trip the threshold, confirmed the lock, then cleared it (and noted the PowerShell path is faster than clicking through `dsa.msc`):

```
Get-ADUser steven.tech -Properties LockedOut    # LockedOut: True
Unlock-ADAccount -Identity steven.tech          # LockedOut back to False
```

## What I would do differently in production

The 14-character and lockout numbers are a CIS / NIST 800-171 baseline, but I would not run a whole domain off one Default Domain Policy. I would use a Fine-Grained Password Policy to put a stronger rule on admin and service accounts than on standard users. I would also balance the lockout threshold against help-desk load, because every lockout is a ticket and the one-line `Unlock-ADAccount` becomes a daily request, not a rare event. And an audit trail that only lives on the box being attacked is not much of a control, so I would forward the 4624 and 4625 events off the DC to a central log or SIEM, and protect the tiered admin account further with smart-card or MFA.

## Evidence

![The starting point: the existing `lab.local` domain and OU tree, with the Departments > IT > Users path and the AGDLP group OUs.](screenshots/ad-ou-domain-structure.png)

<sub><b>Fig 1.</b> <i>The starting point: the existing `lab.local` domain and OU tree, with the Departments > IT > Users path and the AGDLP group OUs.</i></sub>

![Creating the tiered accounts, including the `steven.admin` password rejection and the "account already exists" retry described above.](screenshots/ad-new_ou-new_users-1.png)

<sub><b>Fig 2.</b> <i>Creating the tiered accounts, including the `steven.admin` password rejection and the "account already exists" retry described above.</i></sub>

![`steven.admin` after the fix: enabled, in `OU=Admin Accounts`.](screenshots/ad-steven.admin-enabled.png)

<sub><b>Fig 3.</b> <i>`steven.admin` after the fix: enabled, in `OU=Admin Accounts`.</i></sub>

![Password policy in the Default Domain Policy: length 14, complexity enabled, max age 90, history 24.](screenshots/ad-gpo-password-policy.png)

<sub><b>Fig 4.</b> <i>Password policy in the Default Domain Policy: length 14, complexity enabled, max age 90, history 24.</i></sub>

![Lockout policy: threshold 5, duration 15, reset 15.](screenshots/ad-gpo-lockout-policy.png)

<sub><b>Fig 5.</b> <i>Lockout policy: threshold 5, duration 15, reset 15.</i></sub>

![The policy proven in force on the DC, not just configured (`net accounts`).](screenshots/ad-ps-account_password-policy.png)

<sub><b>Fig 6.</b> <i>The policy proven in force on the DC, not just configured (`net accounts`).</i></sub>

![The corrected machine-side lock control: Interactive logon, Machine inactivity limit = 900.](screenshots/ad-gpo-inactivity-policy.png)

<sub><b>Fig 7.</b> <i>The corrected machine-side lock control: Interactive logon, Machine inactivity limit = 900.</i></sub>

![The key step: `gpresult /r` on Client02 listing Workstation Lockdown under Applied Group Policy Objects.](screenshots/ad-gpresult-workstation_lockdown.png)

<sub><b>Fig 8.</b> <i>The key step: `gpresult /r` on Client02 listing Workstation Lockdown under Applied Group Policy Objects.</i></sub>

![Audit policy live on the box: Logon, User Account Management, and Credential Validation all Success and Failure.](screenshots/ad-auditpol-log-status.png)

<sub><b>Fig 9.</b> <i>Audit policy live on the box: Logon, User Account Management, and Credential Validation all Success and Failure.</i></sub>

![A captured failed logon, Event 4625.](screenshots/ad-ev-login_failure.png)

<sub><b>Fig 10.</b> <i>A captured failed logon, Event 4625.</i></sub>

![A captured successful logon, Event 4624.](screenshots/ad-ev-login_success.png)

<sub><b>Fig 11.</b> <i>A captured successful logon, Event 4624.</i></sub>

![The deliberate lockout: `steven.tech` LockedOut True after tripping the threshold.](screenshots/ad-ps-tech_lock_true.png)

<sub><b>Fig 12.</b> <i>The deliberate lockout: `steven.tech` LockedOut True after tripping the threshold.</i></sub>

![Cleared with `Unlock-ADAccount`, LockedOut back to False.](screenshots/ad-ps-tech_lock_false.png)

<sub><b>Fig 13.</b> <i>Cleared with `Unlock-ADAccount`, LockedOut back to False.</i></sub>

## Takeaway

> Hardening is only real once you verify it landed. I pushed a tiered admin model, a 14-character password and lockout policy, and logon auditing, then proved each one with `gpresult`, `net accounts`, `auditpol`, and live 4624/4625 events instead of trusting the editor. The screen-lock GPO that silently did nothing, because it was a user setting on a computer OU, is exactly why I test outcomes rather than settings.
