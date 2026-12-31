<sub><b>HOME LAB // MICROSOFT 365 &amp; ENTRA ID</b></sub>

# Self-Service Password Reset in Microsoft 365 / Entra ID

**Steven Thebodeau**

<table>
<tr><th align="left">Date</th><td>June 28, 2026</td></tr>
<tr><th align="left">Environment</th><td>Microsoft 365 Business Premium, Microsoft Entra ID P1, SSPR, Microsoft Authenticator</td></tr>
<tr><th align="left">Skills</th><td>Entra ID identity administration, scoped SSPR rollout, combined security-info registration, MFA methods policy, audit reporting</td></tr>
</table>

---

I enabled Self-Service Password Reset on a live Microsoft 365 Business Premium tenant, locked it down to a pilot group, and watched a test user reset their own password with two identity checks, no help desk call. The full flow showed up in the audit log from start to finish.

## The goal

Help desk queues run on password resets. Someone forgets their password, they file a ticket, and the next 10 minutes are gone for both of them. I wanted to remove that ticket entirely. My lab was to set up Entra ID Self-Service Password Reset so a user could verify who they are, reset their own password, and do it without touching my admin accounts or real users. A live tenant means I scope first, then pilot, then measure. So I built this against a single security group holding only a test account, and proved the end-to-end flow actually works.

## The build

I worked in the Microsoft Entra admin center using a Business Premium tenant with an Entra ID P1 license, which SSPR needs for group-scoped rollouts. The P1 part matters. Group-scoped SSPR is a Premium feature, not a free one. With it, I can lock SSPR to a specific group and leave everyone else untouched.

I started with the pilot cohort. I created a cloud security group named `SSPR-Pilot` with assigned membership and put one test user into it, `sspr.test01`. Then I enabled SSPR against that group alone:

```
Entra ID > Password reset > Properties
  Self service password reset enabled = Selected
  Group = SSPR-Pilot
```

Scoping to a group is the entire safety story when you're on a live tenant. If I'd picked All, Entra ID would prompt every real user at their next sign-in and force-enroll every admin. That's not something you do on a directory people depend on for their work.

### Part A: the methods and the rules

I set the reset requirement to two methods. A single leaked factor isn't enough to take over an account:

```
Entra ID > Password reset > Authentication methods
  Number of methods required to reset = 2
```

Here's where I hit the first friction. The per-method toggles I expected to find on that page were gone. It looked gutted. I had a moment of "did I break this?" but I didn't. Microsoft changed the model on September 30, 2025. They retired the old per-feature method management, the separate lists for SSPR and MFA, and moved everything into one unified Authentication methods policy. The SSPR page now only has the "number required" dial. Which methods are available comes from the policy below, and that policy covers both sign-in MFA and password reset. I saw a banner on the page warning that security questions themselves are retiring in March 2027, so I leaned on methods that have better shelf life: Microsoft Authenticator for push approval and email OTP for a one-time code.

```
Entra ID > Authentication methods > Policies
  Microsoft Authenticator = Enabled (All users)
  Email OTP               = Enabled (All users)
  SMS / Voice             = Disabled
```

Next I handled registration and notifications. Users need to register their security info before they can use SSPR, so I set it to trigger at next sign-in. I also set a 180-day re-confirmation window so credentials stay fresh. I turned on notifications so every reset leaves a trail, including alerts when one admin resets another admin's password:

```
Entra ID > Password reset > Registration
  Require users to register when signing in = Yes
  Days before re-confirmation = 180
Entra ID > Password reset > Notifications
  Notify users on password resets = Yes
  Notify all admins when other admins reset their password = Yes
```

### Part B: register and prove it

With the policy live, I registered the test user. I opened a private browser and signed in as `sspr.test01` at the security info page. I enrolled both methods: Microsoft Authenticator for the push notification and an email address for the code. Combined security-info registration means a user registers once and those same methods work for both MFA at sign-in and password reset.

Then the actual proof. I opened another private window and went to the password reset portal. I entered the test user's identity, and the portal walked me through both checks. First came a push notification to the Authenticator app, which I approved. Then it asked for the one-time code from email. I entered it, chose a new password, and got the success screen. No help desk, no escalation, no delay.

## What broke and how I fixed it

I hit two real snags. The first was a knowledge problem. The second taught me more than the build itself.

First, the SSPR Authentication methods page looked almost empty. One checkbox for security questions and a pointer elsewhere, while the global Authentication methods policy showed several methods enabled. I thought I'd misconfigured something. I hadn't. Microsoft unified the old system on September 30, 2025. The per-feature method lists for SSPR and MFA are gone. Now there's one Authentication methods policy that rules both, and the SSPR page only keeps the "number required" setting. The page even has a banner saying security questions retire in March 2027. The lesson: when a Microsoft admin page looks sparse, check if the setting moved before assuming it broke.

Second, and more useful, SSPR wouldn't stay enabled. I'd toggle Properties to Selected, scope it to `SSPR-Pilot`, click Save, get a green success toast, and then refresh the page. The toggle read None again. I thought the save failed, or maybe the P1 license hadn't activated yet. So instead of guessing, I ran a clean test. I flipped the toggle to All and refreshed. If All also reverted, the issue was tenant-level. If All stuck, the problem was the group. What I saw was the real lesson. After I chose All and refreshed, the page came back showing Selected with `SSPR-Pilot` as the group. The configuration had been saving perfectly the whole time. The Properties toggle was just rendering stale cached data on page load. The green toast was telling the truth. The None I kept seeing was a display artifact, not a failed save.

The key lesson: verify a setting by forcing a round-trip instead of trusting what the UI shows first. That's a help desk habit too. Trust the re-read over the optimistic toggle. Confirm the outcome actually landed, not the screen that claims it did.

## What I would do differently in production

Two methods is the right starting floor, but on a production tenant I would push toward Microsoft Authenticator and FIDO2 keys. SMS and email are phishable. I would also gate the whole flow behind Conditional Access rather than leaving sign-in wide open. I'd monitor the registration report to find users who never enrolled, because the unregistered person is the one calling at five o'clock. For a hybrid environment I'd turn on password writeback so an Entra reset flows back into on-prem Active Directory, which is the domain administration piece this cloud-only lab skipped over. And I'd stage the rollout past the pilot group in phases instead of all at once, so a bad method change never lands on the whole company at the same time.

## Evidence

![The pilot cohort: a cloud Security group with assigned membership, holding the single test user the entire rollout is scoped to.](screenshots/entra-sspr-pilot-group.png)

<sub><b>Fig 1.</b> <i>The pilot cohort: a cloud Security group with assigned membership, holding the single test user the entire rollout is scoped to.</i></sub>

![SSPR enabled and pinned to the SSPR-Pilot group, not All users. This scoping decision is what makes this safe to run on a live tenant.](screenshots/entra-sspr-properties-scoped.png)

<sub><b>Fig 2.</b> <i>SSPR enabled and pinned to the SSPR-Pilot group, not All users. This scoping decision is what makes this safe to run on a live tenant.</i></sub>

![Reset requires two methods. The page now only carries the "number required" setting and points to the auth methods policy for everything else, alongside the March 2027 security-questions retirement banner.](screenshots/entra-sspr-auth-methods.png)

<sub><b>Fig 3.</b> <i>Reset requires two methods. The page now only carries the "number required" setting and points to the auth methods policy for everything else, alongside the March 2027 security-questions retirement banner.</i></sub>

![The unified Authentication methods policy, the single source of truth for both MFA and reset: Microsoft Authenticator and Email OTP enabled, SMS and voice off.](screenshots/entra-authmethods-policy.png)

<sub><b>Fig 4.</b> <i>The unified Authentication methods policy, the single source of truth for both MFA and reset: Microsoft Authenticator and Email OTP enabled, SMS and voice off.</i></sub>

![Registration enforced at next sign-in, with a 180-day re-confirmation interval to keep credentials current.](screenshots/entra-sspr-registration-scope.png)

<sub><b>Fig 5.</b> <i>Registration enforced at next sign-in, with a 180-day re-confirmation interval to keep credentials current.</i></sub>

![Reset notifications on for users and for admin-on-admin resets, creating an audit trail for every reset event.](screenshots/entra-sspr-notification-scope.png)

<sub><b>Fig 6.</b> <i>Reset notifications on for users and for admin-on-admin resets, creating an audit trail for every reset event.</i></sub>

![The user side: sspr.test01 registered with Microsoft Authenticator and email, the two factors the reset requires.](screenshots/entra-sspr-user-securityinfo.png)

<sub><b>Fig 7.</b> <i>The user side: sspr.test01 registered with Microsoft Authenticator and email, the two factors the reset requires.</i></sub>

![The reset in action: verification step 1, then step 2, before any new password. Visible proof that the two-method requirement is enforced.](screenshots/entra-sspr-reset-verify.png)

<sub><b>Fig 8.</b> <i>The reset in action: verification step 1, then step 2, before any new password. Visible proof that the two-method requirement is enforced.</i></sub>

![The success screen: the user recovered their own account with zero help desk involvement.](screenshots/entra-sspr-reset-success.png)

<sub><b>Fig 9.</b> <i>The success screen: the user recovered their own account with zero help desk involvement.</i></sub>

![The full self-service reset captured in the audit log, every verification step logged as Success. Proof it is auditable, not just working.](screenshots/entra-sspr-audit-log.png)

<sub><b>Fig 10.</b> <i>The full self-service reset captured in the audit log, every verification step logged as Success. Proof it is auditable, not just working.</i></sub>

## Takeaway

> I rolled out Self-Service Password Reset on a live Microsoft 365 tenant the right way: scoped to a pilot group so it never touched a real account, requiring two identity checks, and proven end to end by having a test user reset their own password and watching every step land in the audit log. A help desk lives on the principle that the best ticket is the one that never reaches the desk. Every password a user can safely reset on their own is time the desk gets back, and doing it scoped-first is how you deliver that to a real tenant without breaking anyone's morning.
