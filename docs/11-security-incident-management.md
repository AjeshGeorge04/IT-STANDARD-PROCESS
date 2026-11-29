# 11. Security Incident Management

> **Purpose:** Respond to security events quickly, calmly, and consistently. Normal incident management (Document 03) restores service. Security incident management also protects data, preserves evidence, and meets legal duties. Both can run at the same time.

---

## 11.1 What Is a Security Incident?

A security incident is any event that threatens the **confidentiality, integrity, or availability** of company information or systems.

**Examples:** phishing that was clicked, a compromised account, malware or ransomware, a lost or stolen device, unauthorised access, data sent to the wrong person, a leaked credential, a vendor reporting a breach.

> **If in doubt, report it.** A false alarm costs minutes. A hidden incident can cost the company. Make it clear to everyone that early reporting is never punished.

## 11.2 Severity Levels

| Severity | Description | Examples | Initial Response |
| --- | --- | --- | --- |
| **S1 Critical** | Confirmed major impact or sensitive data exposure | Ransomware, confirmed data breach, widespread compromise | Immediate, 24/7, major incident process |
| **S2 High** | Serious but contained or limited | Compromised privileged account, targeted attack | Within 30 minutes |
| **S3 Medium** | Single user or device affected | One compromised standard account, contained malware | Within 4 business hours |
| **S4 Low** | Minor or no impact | Phishing reported with no click, policy breach | Within 1 business day |

Security severity can be higher than the service priority. A quiet breach can be S1 while nobody has lost service.

## 11.3 Main Response Flow

```mermaid
flowchart TD
    A[Suspected security event reported or detected] --> B[Service Desk logs ticket tagged Security and alerts Security lead]
    B --> C{Confirmed security incident?}
    C -- No --> D[Handle as normal incident or close with a note]
    C -- Yes --> E[Assign severity S1 to S4]
    E --> F[Contain: isolate device, disable account, block indicator]
    F --> G[Preserve evidence: logs, images, screenshots, timeline]
    G --> H{Personal or regulated data involved?}
    H -- Yes --> I[Involve Data Protection lead and Legal, start breach assessment]
    H -- No --> J[Investigate scope and root cause]
    I --> J
    J --> K[Eradicate: remove malware, reset credentials, patch]
    K --> L[Recover: restore services and monitor closely]
    L --> M[Communicate as per Document 07]
    M --> N[Post-incident review within 5 business days]
    N --> O[Update controls, knowledge articles and awareness]
```

## 11.4 Phishing Report Flow

```mermaid
flowchart TD
    A[User receives suspicious email or message] --> B[User reports it using the report button or security mailbox, does not click]
    B --> C{Did the user click or enter details?}
    C -- No --> D[Security reviews, blocks sender and link, removes from other mailboxes]
    D --> E[Thank the user and close ticket]
    C -- Yes --> F[Treat as compromised account: reset password, revoke sessions, review MFA devices and mailbox rules]
    F --> G[Scan the device]
    G --> H{Signs of data access or forwarding?}
    H -- Yes --> I[Escalate to main response flow, see 11.3]
    H -- No --> J[Monitor the account for 7 days and close with review]
```

## 11.5 First Actions by Incident Type

| Type | First Actions (in order) |
| --- | --- |
| **Compromised account** | Disable or reset, revoke sessions and tokens, check mailbox forwarding rules, review recent sign-ins, check MFA devices |
| **Malware or ransomware** | Isolate from network, do not power off if evidence is needed, alert Security, check backups are safe, do not pay or negotiate without executive and legal direction |
| **Lost or stolen device** | Follow Document 10, Section 10.9 |
| **Data sent to wrong recipient** | Ask recipient to delete, recall if possible, record what data and who, assess notification duty |
| **Vendor breach notice** | Log ticket, identify what data the vendor holds, review contract duties, follow Document 02 |

## 11.6 Rules

- **One incident lead.** One named person coordinates; everyone else supports.
- **Contain first, investigate second**, but do not destroy evidence while containing.
- **Do not discuss details in open channels.** Use a restricted channel or bridge.
- **Keep a timeline** in the ticket: who did what and when.
- **Regulatory clocks start when you become aware.** Involve Data Protection and Legal early. Reporting windows (for example, 72 hours under UK and EU GDPR) are short.
- **Do not blame individuals** during response. Review the process afterwards.
- Compromised credentials mean **all related credentials** are in scope, not just one.

## 11.7 Roles

| Role | Responsibility |
| --- | --- |
| **Security Incident Lead** | Runs the response, makes containment decisions |
| **Service Desk** | Logs, triages, and keeps the user informed |
| **IT Operations** | Executes technical containment and recovery |
| **IT Head** | Approves major actions, escalates to executives |
| **Data Protection Lead / Legal** | Assesses breach duties and external notifications |
| **Communications / HR** | Handles staff, customer, and media messaging as needed |

## 11.8 Post-Incident Review

Use the [Post-Incident Review template](../templates/post-incident-review.md). Cover: timeline, root cause, what worked, what did not, actions with owners and dates. Feed lessons into Problem and Knowledge Management (Document 05), staff awareness, and access reviews (Document 06).

## 11.9 KPIs

| KPI | Example Target |
| --- | --- |
| Time to acknowledge S1 or S2 | Within 15 minutes |
| Time to contain S1 | Within 4 hours |
| Staff phishing report rate | Rising over time (good sign) |
| Post-incident reviews completed on time | 100% for S1 and S2 |
| Review actions closed by due date | 90% or better |

---

*Document owner: Security Lead / Head of IT*
*Version: 1.0.0*
*Last reviewed: November 2026*
*Review cycle: Every 6 months*
*Note: Starting point only, not legal advice. Involve your legal and data protection advisers.*

[← Previous: 10 Asset Management](10-asset-management.md) | [Back to README](../README.md) | [Next: 12 Backup, DR and Continuity →](12-backup-disaster-recovery-and-continuity.md)
