# 13. Service Level Management

> **Purpose:** Agree what "good service" means, measure it honestly, and talk about it openly. This document is the single place where response and resolution targets are defined and reported.

> **Consistency note:** The targets below are examples. If they differ from Documents 01 and 03, decide on one set and update all three so the repository never contradicts itself.

---

## 13.1 Terms

| Term | Meaning |
| --- | --- |
| **SLA (Service Level Agreement)** | Targets agreed with the business |
| **OLA (Operational Level Agreement)** | Targets between internal IT teams |
| **UC (Underpinning Contract)** | Targets agreed with an external vendor |
| **Response time** | Time until a person acknowledges and starts working |
| **Resolution time** | Time until service is restored or request is fulfilled |

## 13.2 Priority Matrix

Priority comes from **impact** (how many people or how much of the business) and **urgency** (how fast it needs fixing).

| | **Urgency High** | **Urgency Medium** | **Urgency Low** |
| --- | --- | --- | --- |
| **Impact High** (company or customers) | P1 | P1 | P2 |
| **Impact Medium** (department or team) | P1 | P2 | P3 |
| **Impact Low** (one person) | P2 | P3 | P4 |

## 13.3 Incident Targets (Example)

| Priority | Response | Update Frequency | Resolution Target |
| --- | --- | --- | --- |
| **P1** | 15 minutes | Every 30 minutes | 4 hours |
| **P2** | 30 minutes | Every 2 hours | 8 business hours |
| **P3** | 4 business hours | Daily | 3 business days |
| **P4** | 1 business day | On request | 5 business days |

## 13.4 Service Request Targets (Example)

| Request Type | Fulfilment Target |
| --- | --- |
| Password reset or account unlock | 30 minutes |
| Standard software installation | 2 business days |
| Access to an application (after final approval) | 1 business day |
| New laptop from stock | 3 business days |
| New laptop requiring purchase | As per supplier lead time, communicated at approval |
| Joiner set-up | Ready on Day 1 when requested 5 business days before |

Approval waiting time is **not** counted against IT.

## 13.5 Clock Rules

- The clock runs during **agreed support hours** (state them clearly).
- The clock **pauses** when the ticket is *Awaiting User* or *Awaiting Vendor*, with a note in the ticket.
- Pausing is for genuine waiting, not for hiding breaches.
- Priority changes are recorded with a reason. The clock does not restart.
- Re-opened tickets within 3 business days continue the original ticket.

## 13.6 Service Level Cycle

```mermaid
flowchart TD
    A[Define services and business needs] --> B[Agree targets with service owners and business]
    B --> C[Configure ticketing tool with priorities, clocks and alerts]
    C --> D[Monitor live performance]
    D --> E{Breach risk or breach?}
    E -- Yes --> F[Alert team lead, escalate per Document 07]
    E -- No --> G[Monthly service report]
    F --> G
    G --> H[Monthly service review with business]
    H --> I[Agree improvements and update targets]
    I --> B
```

## 13.7 Handling a Breach

```mermaid
flowchart TD
    A[Target breached or about to be breached] --> B[Ticket owner informs requester with a new honest estimate]
    B --> C[Team lead reviews and removes blockers]
    C --> D{Still at risk?}
    D -- Yes --> E[Escalate to IT Head and involve vendor or other teams]
    D -- No --> F[Continue and update the requester]
    E --> F
    F --> G[Record cause of breach in ticket]
    G --> H[Include in monthly review trends]
```

## 13.8 Monthly Service Report Contents

- Tickets opened, closed, and backlog (incidents and requests)
- SLA achievement per priority and per request type
- Major incidents and their causes
- Top 5 recurring issues and the problem records raised
- Customer satisfaction results and comments
- Changes: number, success rate, failed or emergency changes
- Asset, security, and backup highlights (Documents 10, 11, 12)
- Actions from the last review and their status

## 13.9 KPIs

| KPI | Example Target |
| --- | --- |
| P1 and P2 incidents resolved within target | 95% or better |
| P3 and P4 incidents resolved within target | 90% or better |
| Service requests fulfilled within target | 90% or better |
| First contact resolution | 60% or better |
| Customer satisfaction | 85% positive or better |
| Reopened ticket rate | Below 5% |

Report the number **and** the trend. A target met by gaming the clock is worse than a target missed honestly.

---

*Document owner: IT Service Owner / Service Desk Manager*
*Version: 1.0.0*
*Last reviewed: November 2026*
*Review cycle: Every 6 months*

[← Previous: 12 Backup, DR and Continuity](12-backup-disaster-recovery-and-continuity.md) | [Back to README](../README.md)
