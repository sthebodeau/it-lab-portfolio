# Device Compliance and Conditional Access with Microsoft Intune

**Environment:** Microsoft 365 Business Premium, Microsoft Intune, Microsoft Entra ID P1, Microsoft Defender for Business, Windows 11
**Skills:** Microsoft Intune compliance policies, PowerShell detection scripts with JSON output, Microsoft Defender for Business onboarding, Entra ID Conditional Access, BitLocker recovery key verification, log-based troubleshooting
**Date:** December 29, 2026

I set up Microsoft Intune compliance on one Windows 11 laptop in my own live Microsoft 365 Business Premium tenant, then added a custom PowerShell check for two settings the built-in policy does not cover. The check caught a real gap. Defender tamper protection was off because the laptop had never been onboarded to Defender for Business. After I onboarded it, the device reported tamper protection on. I also built three Conditional Access policies, but they are in report-only mode, so nothing is enforced yet.

The scope is one device. Security defaults are still on, and I have not reviewed any report-only sign-in results yet.

**Update, December 31, 2026.** I checked the report-only results on my own sign-ins, turned off security defaults, and switched the MFA and legacy authentication policies to On. The compliant-device policy is still in report-only. I also corrected the third snag below, which I had first written up as a misconfiguration. The rest of this page describes the state on December 29.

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

## What I would do differently in production

The biggest gap is the pilot. On one laptop, report-only stands in for a pilot ring, but it cannot show how a policy behaves on different hardware or for a different user. I would start with a pilot group of real second devices and review the report-only sign-in results before each switch to enforcement.

Every detection also needs a matching fix. Here the script found the gap and I corrected it by hand. At scale I would pair each detection with an enforcing configuration policy, or with remediation scripts on a license that includes them. I would also add the Defender device risk score to the compliance policy, so a device with an active threat becomes noncompliant on its own. The connector page flags that setting as not yet configured.

Grace periods should come from measured reporting delays, and the notification email should state the deadline so a user knows how long they have.

For Conditional Access, I would enforce in this order: MFA first, the legacy authentication block second, and the compliant-device requirement last, and only while the device shows compliant. I would require phishing-resistant MFA for admin roles in a separate policy. Local administrator accounts would move under Windows LAPS, so the `EnabledLocalAdmins` check counts one managed account with a rotated password. Last, I would export the policies with Microsoft Graph so the configuration can be reviewed and reproduced.

## Evidence

![Standard Windows compliance policy: Device Health and System Security checks all set to Required, including BitLocker, TPM, and real-time protection.](screenshots/standard-compliance-settings.png)

![Standard policy actions: email sent immediately, device marked noncompliant after 1 day, assigned to the Intune-Windows-All group.](screenshots/standard-compliance-actions.png)

![Standard policy Monitor tab showing 1 compliant, 0 noncompliant, 1 total for the laptop.](screenshots/standard-compliance-monitor.png)

![Custom compliance policy: TamperProtected set to isEquals and EnabledLocalAdmins set to lessEquals, with the script running every 8 hours.](screenshots/custom-compliance-settings.png)

![Custom compliance policy actions: email sent immediately, device marked noncompliant after 1 day, same Intune-Windows-All assignment.](screenshots/custom-compliance-actions.png)

![The delivered noncompliance email, lower half, showing the what-to-do steps, the common causes, and the sign-off.](screenshots/noncompliance-email.png)

![Entra ID BitLocker keys page for the laptop, showing one recovery key escrowed for the operating system drive.](screenshots/bitlocker-key-escrow.png)

![Intune's Microsoft Defender for Endpoint connector with connection status Enabled.](screenshots/defender-connector-enabled.png)

![PowerShell on the laptop after onboarding: IsTamperProtected returns True and the Sense service is Running.](screenshots/tamper-protection-verified.png)

![Conditional Access summary for Require MFA for all users, report-only on December 29. "Client apps: 1 included" is how the summary shows the default of all client types.](screenshots/ca-require-mfa.png)

![Conditional Access summary for Block legacy authentication, report-only, block access, with Client apps set to Exchange ActiveSync clients and Other clients. This is the only policy with a Client apps condition set.](screenshots/ca-block-legacy-auth.png)

![Conditional Access summary for Require compliant device on Windows, report-only on December 29. "Client apps: 1 included" is the default of all client types. The Windows Phone platform shown here has since been removed.](screenshots/ca-require-compliant-device.png)

## Takeaway

I built Intune device compliance on one Windows 11 laptop and added a custom PowerShell check for Defender tamper protection and local administrator accounts. The check caught a real gap, which I closed by onboarding the device to Defender for Business. The agent log then showed that the fix reached Intune about a day after it reached the device. I also built three Conditional Access policies in report-only mode. I misread a summary line on two of them as a mistake, and the policy JSON showed they were correct. As of December 31, the MFA and legacy authentication policies are enforced and the compliant-device policy is still in report-only. A compliance state is a report with a delay, so I check the device and the agent log before I trust the portal.
