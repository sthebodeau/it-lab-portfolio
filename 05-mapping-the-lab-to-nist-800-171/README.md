<sub><b>HOME LAB // SECURITY FRAMEWORKS &amp; COMPLIANCE</b></sub>

# Mapping a Home Lab to NIST 800-171 Controls

**Steven Thebodeau**

<table>
<tr><th align="left">Date</th><td>June 2026</td></tr>
<tr><th align="left">Environment</th><td>NIST 800-171, NIST 800-53, RMF</td></tr>
<tr><th align="left">Skills</th><td>Control-family mapping, RMF lifecycle, compliance vocabulary</td></tr>
</table>

---

Taking the hands-on home-lab builds I ran (Active Directory hardening, a domain-controller backup-and-restore drill, pfSense network segmentation, and a break-glass DC recovery) and mapping each one to the NIST 800-171 control family it satisfies, so a configuration I built can be named by its control rather than described in the abstract.

## The goal

A control framework is easy to read and hard to connect to real systems. The goal here was to close that gap on my own environment: point at a thing I actually configured, the password GPO, the audit policy, the firewall rules, and name the control family it belongs to. NIST 800-171 is the standard a defense manufacturer's IT most often lives under: how to protect Controlled Unclassified Information (CUI) in a non-federal system, 110 controls across 14 families numbered 3.1 to 3.14.

## The mapping

| What I built | 800-171 family | The control idea it satisfies |
|---|---|---|
| Tiered admin account, daily work as a standard user, elevate only for admin tasks | 3.1 Access Control | Limit access to authorized users; least privilege; separate privileged from non-privileged accounts |
| Machine inactivity limit = 900 (auto-lock at 15 minutes) | 3.1 Access Control | Session lock after inactivity |
| 14-character password, complexity, and lockout policy by GPO | 3.5 Identification and Authentication | Enforce password complexity and authenticator management; lock after repeated bad attempts |
| Logon auditing, 4624 / 4625 in the Security log, verified live | 3.3 Audit and Accountability | Create and retain audit records, capture success and failure of logon for review |
| Windows Server Backup plus a tested DSRM authoritative restore | 3.8 Media Protection (3.8.9) | Protect backup CUI and provide a recovery capability that is actually exercised |
| Three-segment network with inter-segment deny rules | 3.13 System and Communications Protection | Monitor and control communications at boundaries; isolate subnetworks |
| pfSense default-deny, allow by exception, log-verified rules | 3.13 System and Communications Protection | Deny network traffic by default, permit by exception at the boundary |
| Break-glass DC recovery, restored then re-hardened the box | 3.1 / 3.6 (Access Control / Incident Response) | Controlled privileged-access recovery, returned to a known-good hardened state |
| The journal and screenshots themselves, every lab evidenced | 3.12 Security Assessment | Document controls, assess that they work, keep the evidence |

One nuance worth stating, because it shows the mapping is not just pattern-matching: 800-171 is built around protecting the **confidentiality** of CUI, so it is comparatively light on contingency and disaster-recovery controls. My backup-and-restore work maps to 800-171 at 3.8.9 (protect backup CUI at storage locations), but the fuller home for "test your restores on a schedule" is the 800-53 Contingency Planning (CP) family, which the Risk Management Framework would pull in for a moderate-impact system. Knowing where a control does and does not live is the difference between reading a glossary and understanding the frameworks.

## How the frameworks fit together

The Risk Management Framework (RMF) is the six-step lifecycle, and the order is the point: **Categorize** the system by impact, **Select** controls from NIST 800-53, **Implement** them, **Assess** that they actually work, **Authorize** (a senior official accepts the residual risk and signs the Authority to Operate), then **Monitor** continuously because systems drift and threats change.

The mental model that ties the acronyms together: RMF is the process, 800-53 and 800-171 are the control catalogs the process selects from (800-171 is the CUI-focused subset of the larger 800-53 parent), and NISPOM (now 32 CFR Part 117) and DAAPM are the cleared-contractor rules that say which process and controls apply. It is categorize the system, apply the right controls, prove they work, get sign-off, and keep watching.

## Scope and honest limits

This is a control-mapping exercise on a home lab, not a formal authorization. I have not run an RMF authorization package or worked in eMASS, and I would not present the vocabulary as hands-on assessment experience. What this exercise demonstrates is that the configurations are real and that I can connect each one to the control it satisfies. The documentation and traceability discipline the frameworks are built around, doing things to a defined control instead of improvising and keeping the evidence, is the same discipline these labs were run with throughout. Three acronyms that come up and are worth knowing cold: a **POA&M** is a Plan of Action and Milestones (the documented list of control gaps and how they get closed), an **SSP** is a System Security Plan (describes the system and how each control is met), and an **ATO** is the Authority to Operate (the sign-off that accepts residual risk).

## Takeaway

> I mapped every lab I built to its NIST 800-171 family, so I can point at the password policy and call it identification and authentication, the logging and call it audit and accountability, the segmentation and call it system and communications protection. The frameworks are the same documentation and traceability discipline the labs were already run with, applied to information systems, and knowing where a control like disaster recovery actually lives (800-53 CP, not 800-171) is what separates understanding the frameworks from reciting them.
