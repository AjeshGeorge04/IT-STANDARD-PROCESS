# 12. Backup, Disaster Recovery and Continuity

> **Purpose:** Make sure the business can recover its data and services after a failure, mistake, attack, or disaster, within a time everyone agreed in advance. A backup that has never been restored is only a hope.

---

## 12.1 Key Terms in Plain English

| Term | Meaning |
| --- | --- |
| **Backup** | A separate copy of data used to restore it |
| **RPO (Recovery Point Objective)** | How much data we can afford to lose, measured in time. RPO of 1 hour means we accept losing up to 1 hour of work |
| **RTO (Recovery Time Objective)** | How long we can afford to be down before service is restored |
| **DR (Disaster Recovery)** | The plan to restore IT systems after a major failure |
| **BCP (Business Continuity Plan)** | How the business keeps operating while IT is recovering |

## 12.2 Service Tiers (Example)

Agree these with business owners. Not every system needs the most expensive protection.

| Tier | Type of Service | Example RTO | Example RPO |
| --- | --- | --- | --- |
| **Tier 1 Critical** | Customer-facing, payments, core operations | 1 hour | 15 minutes |
| **Tier 2 Important** | Email, collaboration, key business apps | 4 hours | 1 hour |
| **Tier 3 Standard** | Internal tools, reporting | 24 hours | 24 hours |
| **Tier 4 Low** | Archive, test, non-essential | 5 days | 7 days |

Record each service's tier in the asset register or service catalogue.

## 12.3 Backup Standard

- **3-2-1 rule:** 3 copies of data, on 2 different types of storage, with 1 copy offsite or offline.
- At least one copy must be **immutable or offline**, so ransomware cannot encrypt or delete it.
- Backups are **encrypted**, and encryption keys are stored separately.
- Backup accounts use **separate credentials with MFA**, not everyday admin accounts.
- **Cloud and SaaS data** (email, files, code repositories) is not automatically backed up just because it is in the cloud. Check the provider's responsibility.
- Retention is set by business, legal, and regulatory need, and old data is deleted when its period ends.

```mermaid
flowchart TD
    A[Scheduled backup runs] --> B{Job succeeded?}
    B -- Yes --> C[Log result and copy to offsite or immutable storage]
    B -- No --> D[Alert raised and incident ticket created]
    D --> E[Fix cause and re-run backup]
    E --> B
    C --> F[Monthly: restore a sample of files or systems]
    F --> G{Restore successful and within RTO?}
    G -- Yes --> H[Record evidence]
    G -- No --> I[Raise problem record and fix backup design]
    I --> F
```

## 12.4 Disaster Recovery Invocation

```mermaid
flowchart TD
    A[Major incident or disaster affects critical services] --> B[Incident Manager informs IT Head]
    B --> C{Can service be restored in time through normal fix?}
    C -- Yes --> D[Continue normal major incident process, see Document 03]
    C -- No --> E[IT Head and business owner decide to invoke DR]
    E --> F[Notify stakeholders using the contact list, see Document 07]
    F --> G[Recover services in tier order: Tier 1 first]
    G --> H[Business owners validate each recovered service]
    H --> I[Operate in DR mode with regular updates]
    I --> J[Plan return to normal as a controlled change, see Document 04]
    J --> K[Post-incident review and update DR plan]
```

## 12.5 Testing Schedule

| Test | Frequency | Evidence |
| --- | --- | --- |
| Restore a sample of files | Monthly | Ticket with result and time taken |
| Full restore of a Tier 1 application | Quarterly | Test report against RTO and RPO |
| Tabletop exercise (talk through a scenario) | Twice a year | Notes and action list |
| Full failover test for Tier 1 services | Yearly | Report signed off by business owner |
| Contact list and call tree check | Quarterly | Updated list |

Every failed test creates an action with an owner and a date. A failure in a test is a good result, because you found it before a real disaster.

## 12.6 Business Continuity Basics

IT recovery is only part of the story. For each critical business process, the business owner should document:

- What the team does manually while systems are down
- Who is the alternate contact for key roles
- Where people work if the office is unavailable
- How customers and suppliers are informed

IT supports this by providing recovery times and keeping the contact list current.

## 12.7 Roles

| Role | Responsibility |
| --- | --- |
| **IT Head** | Owns the DR plan, approves invocation |
| **Backup / Infrastructure Lead** | Runs backups, tests restores, maintains tooling |
| **Service Owners** | Confirm tier, RTO, and RPO, validate recovery |
| **Business Owners** | Maintain continuity plans and sign off tests |
| **Security Lead** | Protects backups, advises on ransomware recovery |

## 12.8 Checklist

- [ ] Every critical service has a tier, RTO, and RPO agreed by its business owner
- [ ] 3-2-1 backup in place, with an offline or immutable copy
- [ ] Backup failures raise tickets automatically
- [ ] Restore tests done on schedule, evidence stored
- [ ] DR plan and contact list reviewed in the last 6 months
- [ ] Recovery documentation stored outside the systems it recovers

## 12.9 KPIs

| KPI | Example Target |
| --- | --- |
| Backup job success rate | 98% or better, failures fixed within 1 business day |
| Restore tests completed on schedule | 100% |
| Tier 1 recovery tests meeting RTO and RPO | 100% |
| Open DR test actions past due date | Zero |

---

*Document owner: Head of IT / Infrastructure Lead*
*Version: 1.0.0*
*Last reviewed: November 2026*
*Review cycle: Every 6 months*

[← Previous: 11 Security Incident Management](11-security-incident-management.md) | [Back to README](../README.md) | [Next: 13 Service Level Management →](13-service-level-management.md)
