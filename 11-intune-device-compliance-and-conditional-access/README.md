<sub><b>HOME LAB // MICROSOFT INTUNE &amp; ENTRA ID</b></sub>

# Device Compliance and Conditional Access with Microsoft Intune

**Steven Thebodeau**

<table>
<tr><th align="left">Date</th><td>December 29, 2026</td></tr>
<tr><th align="left">Environment</th><td>Microsoft 365 Business Premium, Microsoft Intune, Microsoft Entra ID P1, Microsoft Defender for Business, Windows 11</td></tr>
<tr><th align="left">Skills</th><td>Microsoft Intune compliance policies, PowerShell detection scripts with JSON output, Microsoft Defender for Business onboarding, Entra ID Conditional Access, Windows LAPS, attack surface reduction rules in audit, BitLocker recovery key verification, log-based troubleshooting</td></tr>
</table>

---

I set up Microsoft Intune compliance on one Windows 11 laptop in my own live Microsoft 365 Business Premium tenant, then added a custom PowerShell check for two settings the built-in policy does not cover. The check caught a real gap. Defender tamper protection was off because the laptop had never been onboarded to Defender for Business. After I onboarded it, the device reported tamper protection on. I also built three Conditional Access policies, but they are in report-only mode, so nothing is enforced yet.

The scope is one device. Security defaults are still on, and I have not reviewed any report-only sign-in results yet.

**Update, December 31, 2026.** I checked the report-only results on my own sign-ins, turned off security defaults, and switched the MFA and legacy authentication policies to On. The compliant-device policy is still in report-only. I also added the Defender risk score to compliance, put attack surface reduction rules in audit, and moved the local administrator account under Windows LAPS. Parts A to C and the first three snags describe the state on December 29, with the third snag corrected. The December 31 follow-up section covers what changed after that.

## The goal

Compliance decides whether a device is healthy enough to trust. Conditional Access decides what an unhealthy device can reach. I wanted to build both halves and see each one work. A compliance policy by itself blocks nothing. It reports a state, and Conditional Access is what turns "noncompliant" into "no access."

So I built compliance first, on the only device I have. The worst case of a bad Conditional Access policy is losing Microsoft 365 access until I fix it from a break-glass admin account. Conditional Access never blocks the local Windows sign-in, only cloud resources.

## The build

Every Intune policy targets one assigned-membership security group, `Intune-Windows-All`, which holds the laptop. The Conditional Access policies apply to all users and all resources instead, with the break-glass admin account excluded.

### Part A: compliance policies and the email template

I started with the standard Windows compliance policy. Under Device Health it requires BitLocker, Secure Boot, and Code Integrity. Under System Security it requires the firewall, TPM, antivirus, antispyware, Microsoft Defender Antimalware, current security intelligence, and real-time protection.

```
Standard Windows compliance policy
  Device Health
    BitLocker                             = Required
    Secure Boot                           = Required
    Code Integrity                        = Required
  System Security
    Firewall, TPM, Antivirus, Antispyware = Required
    Microsoft Defender Antimalware        = Required
    Defender security intelligence        = Up to date
    Real-time protection                  = Required
  Actions for noncompliance
    Send email to end user                = Immediately
    Mark device noncompliant              = After 1 day
  Assignment                              = Intune-Windows-All
```

The Monitor tab showed 1 compliant, 0 noncompliant, 1 total.

The noncompliance email uses Intune's built-in tokens, `{{UserName}}`, `{{DeviceName}}`, and `{{OSAndVersion}}`. It tells the user to open Company Portal, check status, follow the steps, and restart, and it lists the common causes of a failing check.

I also confirmed that the recovery key for the operating system drive is escrowed in Entra ID.

```
Entra ID > Devices > (the laptop) > BitLocker keys
  Operating system drive: 1 recovery key escrowed
```

### Part B: the custom compliance script

The built-in settings have no check for Defender tamper protection or local administrator accounts. Intune only offers custom compliance when you create a policy, so this is a second policy next to the standard one. It has two parts: a discovery script and a rules file.

The script returns one line of compressed JSON. `TamperProtected` comes from `Get-MpComputerStatus`. `EnabledLocalAdmins` counts the enabled local accounts in the Administrators group and skips the Entra entries.

```powershell
$tamper = [bool](Get-MpComputerStatus).IsTamperProtected

$members = @(([ADSI]"WinNT://./Administrators,group").Invoke('Members')) | ForEach-Object {
    $_.GetType().InvokeMember('ADsPath', 'GetProperty', $null, $_, $null)
}
$localNames = $members |
    Where-Object { $_ -match "/$env:COMPUTERNAME/" } |
    ForEach-Object { ($_ -split '/')[-1] }
$enabledLocalAdmins = @($localNames | Where-Object {
    (Get-LocalUser -Name $_ -ErrorAction SilentlyContinue).Enabled
}).Count

$result = @{
    TamperProtected    = $tamper
    EnabledLocalAdmins = $enabledLocalAdmins
}
return $result | ConvertTo-Json -Compress
```

The script reads the group through ADSI instead of `Get-LocalGroupMember`. On an Entra-joined device, the Administrators group holds Entra role SIDs that do not resolve to names, and `Get-LocalGroupMember` is known to throw on unresolvable members. A compliance script that errors reports nothing useful.

The script only detects and reports. Intune remediation scripts need a Windows Enterprise license, which Business Premium does not include, so I fixed the gap by hand (see the first snag below).

I tested the script locally before uploading it. The output on the laptop was this:

```
{"TamperProtected":false,"EnabledLocalAdmins":1}
```

That told me before deployment that the tamper check would fail. That was the point of the test: a real finding to remediate.

The rules file says what each value must be. The `SettingName` has to match the script's output key exactly, including case, because that name is the contract between the two files. These are the fields that decide the tamper protection rule:

```json
{
  "SettingName": "TamperProtected",
  "Operator": "IsEquals",
  "DataType": "Boolean",
  "Operand": true
}
```

Each rule also carries a `MoreInfoUrl` and a remediation title and description, which is the text the user sees in Company Portal when the check fails.

The `EnabledLocalAdmins` rule has the same shape, with the `lessEquals` operator and an operand of 1, so one enabled local administrator passes. The custom policy runs every 8 hours as SYSTEM in a 64-bit PowerShell host, with the same email action as the standard policy and a noncompliance mark after 1 day.

### Part C: Defender onboarding and Conditional Access in report-only

Tamper protection is a Defender setting, so the next step was connecting Defender for Business to Intune. When the Defender portal offered to switch to the simplified Defender for Business configuration, I stayed with Intune. One place owns the device policies, and it is the tool larger environments use. The laptop is onboarded with Intune as the management tool, and the Intune connector status reads Enabled.

I checked the result from the device:

```powershell
(Get-MpComputerStatus).IsTamperProtected; (Get-Service Sense).Status
```

```
True
Running
```

The Defender onboarding state registry value read 1, which is the onboarded value.

Conditional Access went in as report-only, so each policy logs what it would do without enforcing anything. The break-glass admin account is excluded from all three policies. There is no pilot ring on one laptop, so report-only is the staging step that replaces one.

| Policy | Grant | Notes |
|---|---|---|
| Require MFA for all users | Require multifactor authentication | Client apps not configured, so it covers every client type (third snag) |
| Block legacy authentication | Block access | Client apps: Exchange ActiveSync clients and Other clients |
| Require compliant device on Windows | Require device to be marked as compliant | Device platforms: Windows, plus retired Windows Phone, since removed |

All three policies are report-only and apply to all users and all resources. Nothing is enforced. Security defaults are still on, and I have not reviewed any report-only sign-in results yet.

## What broke and how I fixed it

Three snags came up. The first was a real security gap. The second was a timing problem the portal would not have shown me. The third was a summary line I misread.

### Snag 1: the custom script caught a real gap

**Symptom.** The first run of the custom policy reported tamper protection off. The output was `{"TamperProtected":false,"EnabledLocalAdmins":1}`, logged at 2026-12-28 10:05. The noncompliance email arrived the same morning.

**Cause.** The laptop was enrolled in Intune but had never been onboarded to Defender for Business, so nothing was managing tamper protection. Real-time protection was on the whole time, which is why the standard policy showed the laptop compliant. The built-in settings had no check for tamper protection.

**Fix.** I onboarded the laptop to Defender for Business through the Intune connection, between about 10:17 and 10:34 that morning. Tamper protection was on once the laptop was onboarded.

**Verification.** A local check then returned `True` for tamper protection and `Running` for the Sense service.

**Lesson.** A passing real-time protection check says nothing about tamper protection, so check each setting a policy depends on.

### Snag 2: the fix reached the device about 24 hours before Intune knew

**Symptom.** I expected the custom policy to clear at its next 8-hour run. It did not. The next run came the following morning. The Intune Management Extension log, `C:\ProgramData\Microsoft\IntuneManagementExtension\Logs\HealthScripts.log`, shows both runs:

```
2026-12-28 10:05   {"TamperProtected":false,"EnabledLocalAdmins":1}
2026-12-29 10:24   {"TamperProtected":true,"EnabledLocalAdmins":1}
```

**Cause.** The 8-hour interval is the earliest the script can run again. The Intune agent only runs it while the laptop is on and awake. The laptop was not running at the 8-hour mark, so the run slid to the next morning.

**Why it matters.** For about 24 hours the device was fixed, but Intune still held the failing result. The grace period on that policy is 1 day, and the stale result and the grace period ran out at nearly the same time. With the compliant-device rule enforced, that gap decides whether a fixed laptop still gets locked out of email.

**What saved it.** I first set the custom policy to mark the device noncompliant immediately, then changed it to 1 day so it matched the standard policy. That change was for consistency, and I made it before I knew about the delay. With "immediately," the device would have sat noncompliant for a full day after the fix. The 1-day value covered the gap by luck, with almost no margin.

**Verification.** I read the run times from the agent log. The 2026-12-29 10:24 run returned the corrected value.

**Lesson.** Compliance state is a report with a delay, so read the agent log for real run times and size the grace period to cover that delay.

### Snag 3: a summary line that looked like a misconfiguration

**Symptom.** The policy summaries for "Require MFA for all users" and "Require compliant device on Windows" both show `Client apps: 1 included`. I had not set a Client apps condition on either one.

**What I assumed.** I read it as a condition switched on by mistake with one client type selected. That would narrow each policy to that client type, and every other sign-in would skip it. I wrote it up that way and planned to switch the condition off.

**What it was.** In the editor, the Client apps condition was already set to not configured on both policies. I downloaded the policy JSON to see what was stored:

```json
"clientAppTypes": ["all"]
```

A policy with no Client apps condition is stored with the single value `all`, and the summary counts that one entry as "1 included." Both policies covered every client type the whole time. The Report-only tab on a sign-in agreed: both policies applied to it.

**Fix.** Nothing to change on Client apps. The compliant-device policy did list the retired Windows Phone platform next to Windows. That was harmless, and I removed it.

**Lesson.** A summary count is not the setting, so read the policy JSON before changing a policy or calling it broken.

## December 31 follow-up

Two days later I enforced part of Conditional Access and added three device controls. I checked each one on the device or in a log before I counted it as done.

### Enforcing Conditional Access

Before switching anything on, I opened one of my own sign-ins and read its Report-only tab.

```
Require MFA for all users             Report-only: Success
Require compliant device on Windows   Report-only: Success
Block legacy authentication           Report-only: Not applied
```

Success means the sign-in would have passed with the policy enforced. Not applied is correct for the legacy block, because this was a modern sign-in. One sign-in of my own is a small sample, and it is all one user on one laptop can give.

I then turned off security defaults and switched the MFA and legacy authentication policies to On in the same sitting, so there was no gap without MFA. The compliant-device policy stays in report-only for a few more days. It is the one that can lock a device out, so it goes last.

### Defender risk score in compliance

In the Intune Defender connector I turned on compliance evaluation for Windows devices. Then I added one setting to the standard compliance policy: the device must be at or under a machine risk score of Medium. A device with a high-risk active threat now becomes noncompliant without anyone acting. The per-setting status shows the new setting Compliant next to the other ten.

### Attack surface reduction rules in audit

I deployed an attack surface reduction rules policy with every rule set to Audit. Audit logs what a rule would have blocked and blocks nothing. I work on this laptop, so a rule in Block mode could stop a tool I use, and the audit data shows that before it happens.

I verified it on the device from an elevated PowerShell:

```powershell
(Get-MpPreference).AttackSurfaceReductionRules_Actions
```

The output was a `2` for every rule. `2` is audit, `1` is block, and `0` is off. No rule is in Block mode, and I have not reviewed the audit results yet.

### Windows LAPS, and a fourth snag

Windows LAPS gives the local administrator account a random password, rotates it, and stores it in Entra ID. I enabled LAPS in the Entra device settings and deployed an Intune account protection policy: back up to Entra ID, a 30-day password age, 14 characters with all four character types, and a reset 24 hours after the password is used.

**Symptom.** The policy applied at 09:03 and the LAPS event log reported success. The password date on my local administrator account had not changed.

**Cause.** The log named the account it had updated:

```
09:03:21  10029  LAPS successfully updated Azure Active Directory with the new password.
09:03:21  10020  LAPS successfully updated the local admin account with the new password.
                 Account name: WLapsAdmin
```

The policy had automatic account management switched on. With that setting on, LAPS creates and manages its own account, named `WLapsAdmin` by default, and ignores the administrator account name in the policy. The new account was disabled. LAPS was rotating a password nobody could use, and my real administrator account was unmanaged.

**Fix.** I turned automatic account management off in the policy, synced the laptop, and ran `Invoke-LapsPolicyProcessing` from an elevated PowerShell instead of waiting for the hourly run.

**Verification.** The 09:14 run updated the intended account and removed the one LAPS had created:

```
09:14:33  10022  Automatic account management enabled: 0
09:14:35  10020  LAPS successfully updated the local admin account with the new password.
                 Account name: (the laptop's local administrator)
09:14:35  10097  LAPS deleted the previously managed account.
                 Account name: WLapsAdmin
```

The account's password date changed to 09:14, and Entra shows a rotation at 9:14:36 AM with the next one due 30 days later. I have not yet retrieved the password and used it, so the reset after use is untested.

**Lesson.** "Succeeded" means the policy ran, so check which object it acted on.

## What I would do differently in production

The biggest gap is the pilot. On one laptop, report-only stands in for a pilot ring, but it cannot show how a policy behaves on different hardware or for a different user. I would start with a pilot group of real second devices and review the report-only sign-in results before each switch to enforcement.

Every detection also needs a matching fix. Here the script found the gap and I corrected it by hand. At scale I would pair each detection with an enforcing configuration policy, or with remediation scripts on a license that includes them.

Grace periods should come from measured reporting delays, and the notification email should state the deadline so a user knows how long they have.

For Conditional Access, I would review report-only results across many users and client types before enforcing. Here I had only my own sign-ins. I would require phishing-resistant MFA for admin roles in a separate policy. For LAPS, I would test password retrieval and the reset after use before relying on it. The attack surface reduction rules would move to Block one at a time, each after its audit data is reviewed. Last, I would export the policies with Microsoft Graph so the configuration can be reviewed and reproduced.

## Evidence

![Standard Windows compliance policy: Device Health and System Security checks all set to Required, including BitLocker, TPM, and real-time protection.](screenshots/standard-compliance-settings.png)

<sub><b>Fig 1.</b> <i>Standard Windows compliance policy: Device Health and System Security checks all set to Required, including BitLocker, TPM, and real-time protection.</i></sub>

![Standard policy actions: email sent immediately, device marked noncompliant after 1 day, assigned to the Intune-Windows-All group.](screenshots/standard-compliance-actions.png)

<sub><b>Fig 2.</b> <i>Standard policy actions: email sent immediately, device marked noncompliant after 1 day, assigned to the Intune-Windows-All group.</i></sub>

![Standard policy Monitor tab showing 1 compliant, 0 noncompliant, 1 total for the laptop.](screenshots/standard-compliance-monitor.png)

<sub><b>Fig 3.</b> <i>Standard policy Monitor tab showing 1 compliant, 0 noncompliant, 1 total for the laptop.</i></sub>

![Custom compliance policy: TamperProtected set to isEquals and EnabledLocalAdmins set to lessEquals, with the script running every 8 hours.](screenshots/custom-compliance-settings.png)

<sub><b>Fig 4.</b> <i>Custom compliance policy: TamperProtected set to isEquals and EnabledLocalAdmins set to lessEquals, with the script running every 8 hours.</i></sub>

![Custom compliance policy actions: email sent immediately, device marked noncompliant after 1 day, same Intune-Windows-All assignment.](screenshots/custom-compliance-actions.png)

<sub><b>Fig 5.</b> <i>Custom compliance policy actions: email sent immediately, device marked noncompliant after 1 day, same Intune-Windows-All assignment.</i></sub>

![The delivered noncompliance email, lower half, showing the what-to-do steps, the common causes, and the sign-off.](screenshots/noncompliance-email.png)

<sub><b>Fig 6.</b> <i>The delivered noncompliance email, lower half, showing the what-to-do steps, the common causes, and the sign-off.</i></sub>

![Entra ID BitLocker keys page for the laptop, showing one recovery key escrowed for the operating system drive.](screenshots/bitlocker-key-escrow.png)

<sub><b>Fig 7.</b> <i>Entra ID BitLocker keys page for the laptop, showing one recovery key escrowed for the operating system drive.</i></sub>

![Intune's Microsoft Defender for Endpoint connector with connection status Enabled.](screenshots/defender-connector-enabled.png)

<sub><b>Fig 8.</b> <i>Intune's Microsoft Defender for Endpoint connector with connection status Enabled.</i></sub>

![PowerShell on the laptop after onboarding: IsTamperProtected returns True and the Sense service is Running.](screenshots/tamper-protection-verified.png)

<sub><b>Fig 9.</b> <i>PowerShell on the laptop after onboarding: IsTamperProtected returns True and the Sense service is Running.</i></sub>

![Conditional Access summary for Require MFA for all users, report-only on December 29. "Client apps: 1 included" is how the summary shows the default of all client types.](screenshots/ca-require-mfa.png)

<sub><b>Fig 10.</b> <i>Conditional Access summary for Require MFA for all users, report-only on December 29. "Client apps: 1 included" is how the summary shows the default of all client types.</i></sub>

![Conditional Access summary for Block legacy authentication, report-only, block access, with Client apps set to Exchange ActiveSync clients and Other clients. This is the only policy with a Client apps condition set.](screenshots/ca-block-legacy-auth.png)

<sub><b>Fig 11.</b> <i>Conditional Access summary for Block legacy authentication, report-only, block access, with Client apps set to Exchange ActiveSync clients and Other clients. This is the only policy with a Client apps condition set.</i></sub>

![Conditional Access summary for Require compliant device on Windows, report-only on December 29. "Client apps: 1 included" is the default of all client types. The Windows Phone platform shown here has since been removed.](screenshots/ca-require-compliant-device.png)

<sub><b>Fig 12.</b> <i>Conditional Access summary for Require compliant device on Windows, report-only on December 29. "Client apps: 1 included" is the default of all client types. The Windows Phone platform shown here has since been removed.</i></sub>

![The three Conditional Access policies on December 31: Block legacy authentication and Require MFA for all users are On, and Require compliant device on Windows is in report-only.](screenshots/ca-policies-enforced.png)

<sub><b>Fig 13.</b> <i>The three Conditional Access policies on December 31: Block legacy authentication and Require MFA for all users are On, and Require compliant device on Windows is in report-only.</i></sub>

![Report-only tab on one of my sign-ins before enforcement: MFA and compliant device show Report-only: Success, and the legacy authentication block shows Not applied.](screenshots/ca-report-only-results.png)

<sub><b>Fig 14.</b> <i>Report-only tab on one of my sign-ins before enforcement: MFA and compliant device show Report-only: Success, and the legacy authentication block shows Not applied.</i></sub>

![Require MFA for all users after enforcement, with State On. "Client apps: 1 included" is the default of all client types.](screenshots/ca-require-mfa-enforced.png)

<sub><b>Fig 15.</b> <i>Require MFA for all users after enforcement, with State On. "Client apps: 1 included" is the default of all client types.</i></sub>

![Require compliant device on Windows with the Windows Phone platform removed, still in report-only.](screenshots/ca-require-compliant-device-corrected.png)

<sub><b>Fig 16.</b> <i>Require compliant device on Windows with the Windows Phone platform removed, still in report-only.</i></sub>

![Intune Defender connector, compliance policy evaluation section, with the Windows toggle On.](screenshots/defender-compliance-connector.png)

<sub><b>Fig 17.</b> <i>Intune Defender connector, compliance policy evaluation section, with the Windows toggle On.</i></sub>

![Standard compliance policy setting: require the device to be at or under the machine risk score, set to Medium.](screenshots/compliance-risk-score-setting.png)

<sub><b>Fig 18.</b> <i>Standard compliance policy setting: require the device to be at or under the machine risk score, set to Medium.</i></sub>

![Per-setting compliance for the laptop: all eleven settings Compliant, including the machine risk score.](screenshots/compliance-per-setting-status.png)

<sub><b>Fig 19.</b> <i>Per-setting compliance for the laptop: all eleven settings Compliant, including the machine risk score.</i></sub>

![The ASR - Audit policy in Intune, assigned, platform Windows.](screenshots/asr-audit-policy.png)

<sub><b>Fig 20.</b> <i>The ASR - Audit policy in Intune, assigned, platform Windows.</i></sub>

![PowerShell on the laptop: AttackSurfaceReductionRules_Actions returns 2, the audit value, for every rule.](screenshots/asr-audit-verified.png)

<sub><b>Fig 21.</b> <i>PowerShell on the laptop: AttackSurfaceReductionRules_Actions returns 2, the audit value, for every rule.</i></sub>

![Entra device settings with Microsoft Entra Local Administrator Password Solution (LAPS) set to Yes.](screenshots/laps-entra-enabled.png)

<sub><b>Fig 22.</b> <i>Entra device settings with Microsoft Entra Local Administrator Password Solution (LAPS) set to Yes.</i></sub>

![Entra password recovery page after the first LAPS run at 9:03 AM, password hidden. This run managed the wrong account.](screenshots/laps-rotation-first.png)

<sub><b>Fig 23.</b> <i>Entra password recovery page after the first LAPS run at 9:03 AM, password hidden. This run managed the wrong account.</i></sub>

![Entra password recovery page after the corrected run at 9:14 AM, password hidden, with the next rotation due in 30 days.](screenshots/laps-rotation-corrected.png)

<sub><b>Fig 24.</b> <i>Entra password recovery page after the corrected run at 9:14 AM, password hidden, with the next rotation due in 30 days.</i></sub>

## Takeaway

> I built Intune device compliance on one Windows 11 laptop and added a custom PowerShell check for Defender tamper protection and local administrator accounts. The check caught a real gap, which I closed by onboarding the device to Defender for Business. The agent log then showed that the fix reached Intune about a day after it reached the device. I also built three Conditional Access policies in report-only mode. I misread a summary line on two of them as a mistake, and the policy JSON showed they were correct. As of December 31, the MFA and legacy authentication policies are enforced and the compliant-device policy is still in report-only. I also added the Defender risk score to compliance, put attack surface reduction rules in audit, and moved the local administrator account under Windows LAPS after catching LAPS managing the wrong account. A compliance state is a report with a delay, and a policy that says "succeeded" may have acted on the wrong thing, so I check the device and its logs before I trust the portal.
