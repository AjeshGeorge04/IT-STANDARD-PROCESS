# 10. IT Asset Management (Request to Disposal)

> **Purpose:** Know what we own, who has it, what condition it is in, and what happens to it at the end of its life. Good asset management saves money, closes security gaps, and keeps auditors calm. It also means nobody has to ask "does anyone know where that laptop went?"

---

## 10.1 The Asset Lifecycle at a Glance

Every asset, whether a laptop, phone, server, or software licence, goes through the same ten stages. If a stage is skipped, the asset register becomes wrong, and a wrong register is worse than no register because people trust it.

```mermaid
flowchart LR
    A[1 Request] --> B[2 Approve]
    B --> C[3 Procure]
    C --> D[4 Receive and Tag]
    D --> E[5 Assign and Deploy]
    E --> F[6 Support and Maintain]
    F --> G[7 Review or Refresh]
    G --> H[8 Return and Retire]
    H --> I[9 Secure Disposal]
    I --> J[10 Close and Record]
    F -.-> K[Lost or Stolen]
    K -.-> B
```

**What counts as an asset?**

| Category | Examples |
| --- | --- |
| End-user hardware | Laptops, desktops, monitors, docking stations, phones, tablets |
| Infrastructure | Servers, storage, network switches, firewalls, access points |
| Peripherals and accessories | Headsets, security tokens, smart cards, mobile SIMs |
| Software and subscriptions | Licences, SaaS subscriptions, certificates, domains |
| Cloud resources | Tenants, subscriptions, reserved capacity |

> **Rule of thumb:** If it costs money, holds company data, or connects to the network, it goes in the register. Low-value consumables (cables, mice) are tracked by stock level, not individually.

---

## 10.2 Stage 1 and 2: Request and Approval

**Reuse before you buy.** Always check stock and the returned-equipment pool first. A good laptop from a leaver is often perfectly fine for a new joiner.

```mermaid
flowchart TD
    A[User or manager raises asset request] --> B[Service Desk logs ticket and identifies request type]
    B --> C{Standard catalogue item?}
    C -- Yes --> D[Line Manager approval]
    C -- No --> E[Line Manager approval plus IT Head review of business case]
    D --> F{Available in stock or reuse pool?}
    E --> F
    F -- Yes --> G[Reserve asset and move to Deployment]
    F -- No --> H{Value above manager limit?}
    H -- No --> I[Raise purchase request, see Document 02]
    H -- Yes --> J[Finance approval and budget code confirmed]
    J --> I
    I --> K[Procurement process]
    K --> L[Receiving and Tagging]
```

**Approval matrix (example thresholds, adjust to your company)**

| Request Type | Approver(s) |
| --- | --- |
| Standard catalogue item, below 1,000 | Line Manager |
| Non-standard or above 1,000 | Line Manager plus IT Head |
| Above 5,000 | Add Finance approval and budget owner |
| Above 25,000 or any new vendor | Follow the Procurement and Vendor process (Document 02) |

**Rules**

- No approval, no order. A verbal "yes" does not count; it must be in the ticket.
- Every request has a **named end user or a named location and owner**. "Spare" assets are held by IT, not by individuals.
- Keep a small **standard catalogue** (for example, standard laptop, performance laptop, standard phone). Fewer models means easier support and better pricing.

---

## 10.3 Stage 3 and 4: Procure, Receive and Tag

Buying follows [Document 02](02-procurement-and-vendor-onboarding.md). This section covers what happens when the box arrives.

```mermaid
flowchart TD
    A[Approved purchase order issued] --> B[Delivery arrives at IT or goods-in point]
    B --> C[Check delivery against PO and delivery note]
    C --> D{Correct and undamaged?}
    D -- No --> E[Do not accept, photograph, raise discrepancy with vendor]
    E --> B
    D -- Yes --> F[Create asset record with status In Stock]
    F --> G[Apply asset tag and record serial number]
    G --> H[Record cost, PO number, supplier, warranty start and end]
    H --> I[Build to security baseline: image, encryption, endpoint protection, device management]
    I --> J[Status Ready for Assignment]
    J --> K[Finance matches invoice to PO and receipt]
```

**Rules**

- **Two people, two jobs.** The person who orders should not be the only person who receives. This is the same separation of duties used everywhere else in this standard.
- Every asset gets a **unique tag** before it leaves the IT room. No tag, no handover.
- Never hand over a device that has not been built to the security baseline.
- Receiving checklist:
  - [ ] Quantity and model match the PO
  - [ ] Serial numbers recorded
  - [ ] Packaging and device condition checked
  - [ ] Asset tag applied and register updated
  - [ ] Warranty dates captured
  - [ ] Invoice forwarded to Finance

---

## 10.4 Stage 5: Assign and Deploy

```mermaid
flowchart TD
    A[Asset ready and request approved] --> B[Assign to named user in the register]
    B --> C[Hand over in person or by tracked courier]
    C --> D[User signs equipment acceptance and acceptable use policy]
    D --> E{Signed within 5 business days?}
    E -- No --> F[Reminder to user, then escalate to Line Manager]
    F --> D
    E -- Yes --> G[Status In Use]
    G --> H[Close ticket and notify requester]
```

**Equipment acceptance statement (use as a template)**

> I confirm I have received the equipment listed below in working condition. I understand it remains company property, I will keep it secure, I will report loss or damage immediately to the Service Desk, and I will return it when I leave or when asked.
>
> Asset tag: ____ Serial: ____ Description: ____
> Name: ____ Date: ____ Signature: ____

For new joiners, this step is part of the Day 1 handover in [Document 06](06-joiner-mover-leaver-and-access.md).

---

## 10.5 Stage 6: Support, Maintain and Audit

Once an asset is in use, three things keep the register honest.

**A. Faults and repairs**

- A fault is an **incident** and follows [Document 03](03-incident-management.md).
- Check the warranty before paying for any repair.
- If a replacement or loaner is issued, **record the swap in the register** the same day.
- Status changes to *In Repair* while the asset is away, and back to *In Use* afterwards.

**B. Regular audits**

```mermaid
flowchart TD
    A[Audit cycle starts: full yearly, sample quarterly] --> B[Export asset register]
    B --> C[Compare with device management, network discovery and physical check]
    C --> D{Differences found?}
    D -- Yes --> E[Investigate: missing, unrecorded or wrong owner]
    E --> F{Asset cannot be found?}
    F -- Yes --> G[Start Lost or Stolen process, see 10.8]
    F -- No --> H[Correct the register and record the reason]
    G --> I[Report results to IT Head and Finance]
    H --> I
    D -- No --> I
    I --> J[Record evidence for audit]
```

**C. Ownership changes**

- Movers keep or hand back equipment as part of the Mover flow in Document 06.
- **Never pass a device between people informally.** Every transfer is a ticket and a register update.

---

## 10.6 Stage 7: Review and Refresh

Do not wait for things to break. Review the estate once a year and decide what to keep, repair, or replace.

**Typical refresh triggers (examples)**

| Trigger | Guide |
| --- | --- |
| Age | Laptops about 4 years, phones about 3 years, network equipment per vendor support |
| Vendor support | Operating system or firmware no longer receives security updates |
| Reliability | Repeated faults on the same device |
| Cost | Repair cost approaches half the replacement cost |
| Fitness | Device can no longer run required security tools or business applications |

```mermaid
flowchart TD
    A[Yearly estate review] --> B[List assets near or past refresh triggers]
    B --> C[IT and Asset Owner assess each]
    C --> D{Decision}
    D -- Keep --> E[Note next review date]
    D -- Repair or upgrade --> F[Raise repair or change request]
    D -- Replace --> G[Add to next budget cycle and raise request, see 10.2]
    F --> H[Update register]
    G --> H
    E --> H
```

---

## 10.7 Stage 8: Return and Retire

Assets come back for many reasons: leaver, upgrade, role change, or end of life.

```mermaid
flowchart TD
    A[Return trigger: leaver, mover, upgrade or fault] --> B[Return ticket raised]
    B --> C[Collect asset from user or courier]
    C --> D[Check condition and accessories, compare with register]
    D --> E{Missing or damaged?}
    E -- Yes --> F[Record, inform Line Manager and HR as per policy]
    E -- No --> G[Secure wipe and reset]
    F --> G
    G --> H{Fit for reuse?}
    H -- Yes --> I[Rebuild and return to stock, status In Stock]
    H -- Repairable --> J[Send for repair, status In Repair]
    H -- No --> K[Mark Retired, go to Secure Disposal, see 10.8]
```

**Rules**

- For leavers, equipment must be recovered **before** final pay and exit are signed off, as agreed with HR.
- Wipe **before** reuse, every time. Never hand a previous user's data to the next person.
- Retired assets stay in a **locked area** until they are collected or destroyed.

---

## 10.8 Stage 9 and 10: Secure Disposal and Closure

This is the stage most companies get wrong, and it is where data leaks and compliance failures happen. A laptop in a skip is a data breach waiting for a headline.

```mermaid
flowchart TD
    A[Asset flagged for disposal: end of life, beyond repair or surplus] --> B[Disposal ticket raised with reason]
    B --> C[Asset Owner and IT Head approve]
    C --> D{Above write-off threshold?}
    D -- Yes --> E[Finance approves write-off]
    D -- No --> F{Holds data storage?}
    E --> F
    F -- Yes --> G[Sanitise: verified wipe or physical destruction]
    F -- No --> H[Remove from management tools, network and monitoring]
    G --> I[Record method and keep evidence]
    I --> H
    H --> J[Cancel support, warranty and licences linked to the asset]
    J --> K{Disposal route}
    K -- Resale or donation --> L[Approved partner, record recipient]
    K -- Recycle --> M[Certified e-waste recycler]
    K -- Return to vendor or lessor --> N[Return as per contract]
    L --> O[Collect disposal certificate and chain of custody record]
    M --> O
    N --> O
    O --> P[Update register: status Disposed, date, method, certificate number]
    P --> Q[Finance removes from fixed asset register]
    Q --> R[Close ticket and retain records per policy]
```

**Rules**

- **Data first, asset second.** Storage must be sanitised or destroyed before the device leaves our control. Follow a recognised standard (for example NIST SP 800-88) and keep the evidence.
- Use only **approved, certified disposal partners**. Verify their credentials as you would any other vendor in Document 02.
- Always obtain a **certificate of destruction or recycling** and attach it to the ticket.
- Follow local environmental rules for electrical waste (for example, WEEE rules in the UK and EU).
- Dispose by **approval only**. Nobody takes "old" equipment home, even with good intentions. Any resale or donation goes through the approved route and is recorded.
- The register keeps the record of a disposed asset. **Never delete it**, because it is your audit trail.

**Disposal checklist**

- [ ] Disposal approved in ticket
- [ ] Storage wiped or destroyed, evidence attached
- [ ] Removed from device management, network access, and monitoring
- [ ] Licences, warranties, and support contracts cancelled or reassigned
- [ ] Certificate of disposal received
- [ ] Register updated to *Disposed*
- [ ] Finance notified for fixed asset removal

---

## 10.9 Lost or Stolen Assets

Treat every loss as a potential **security incident**, not just a replacement request.

```mermaid
flowchart TD
    A[User reports lost or stolen asset] --> B[Service Desk logs ticket immediately and treats as security incident]
    B --> C[Remote lock, locate or wipe through device management]
    C --> D[Disable accounts, revoke sessions and tokens]
    D --> E{Sensitive or personal data on device?}
    E -- Yes --> F[Inform Security and Data Protection lead, assess reporting duty]
    E -- No --> G{Stolen?}
    F --> G
    G -- Yes --> H[Report to police and record crime reference]
    G -- No --> I[Manager and IT Head review circumstances]
    H --> I
    I --> J[Update register: status Lost or Stolen]
    J --> K[Insurance claim if applicable]
    K --> L[Replacement through the request flow, see 10.2]
    L --> M[Lessons learned and awareness reminder]
```

**Rules**

- **Report immediately.** The sooner we lock the device, the smaller the risk. Make it clear that early reporting is never punished.
- If personal data may be involved, privacy regulations can impose strict reporting deadlines (for example, 72 hours under UK and EU GDPR). Involve your Data Protection lead straight away.
- Keep *Lost or Stolen* assets in the register for audit, and write them off through Finance once confirmed.

---

## 10.10 Software and Subscription Assets

Software is an asset too, and often the one that quietly costs the most.

- Record **licence type, quantity, cost, renewal date, and owner** for every product.
- Reclaim licences from leavers and inactive users (see Document 06).
- Review usage **before every renewal**. Unused licences (shelfware) are wasted money.
- Raise a renewal reminder **90 days before** the end date, so there is time to negotiate or cancel (see Document 02).
- Only approved software is installed. New software goes through the request and, where needed, vendor review.

```mermaid
flowchart TD
    A[Renewal reminder 90 days before end date] --> B[Owner and IT review usage and need]
    B --> C{Still needed?}
    C -- No --> D[Notify vendor and cancel before notice deadline]
    C -- Yes --> E{Right quantity and price?}
    E -- No --> F[Adjust licence count or renegotiate]
    E -- Yes --> G[Approve renewal per approval matrix]
    F --> G
    D --> H[Update register and reclaim licences]
    G --> H
```

---

## 10.11 Asset Status Definitions

Use one consistent set of statuses everywhere (register, tickets, reports).

| Status | Meaning |
| --- | --- |
| **Requested** | Approved request, asset not yet ordered |
| **Ordered** | Purchase order raised, awaiting delivery |
| **In Stock** | Received, tagged, and ready, held by IT |
| **In Use** | Assigned to a named user or location |
| **In Repair** | Away for repair or under warranty |
| **Lost or Stolen** | Reported missing, under investigation |
| **Retired** | Taken out of service, awaiting disposal |
| **Disposed** | Securely disposed, certificate on file |

## 10.12 Minimum Asset Register Fields

| Field | Why it matters |
| --- | --- |
| Asset tag and serial number | Unique identity |
| Type, make, and model | Support and refresh planning |
| Status | Current lifecycle stage |
| Assigned user or location | Accountability |
| Department and cost centre | Charging and budgeting |
| Purchase date, cost, PO number, supplier | Finance and audit |
| Warranty and support end date | Repair decisions |
| Refresh due date | Budget planning |
| Last audit date | Register accuracy |
| Disposal date, method, and certificate | Compliance evidence |

---

## 10.13 Roles and Responsibilities (RACI)

R = Responsible, A = Accountable, C = Consulted, I = Informed

| Activity | Requester / Manager | Service Desk | IT Operations | IT Head | Finance | Security |
| --- | --- | --- | --- | --- | --- | --- |
| Raise and approve request | R | C | I | A | C (above limit) | I |
| Procure and receive | I | I | R | A | C | I |
| Tag and register | I | C | R | A | I | I |
| Assign and hand over | C | R | R | A | I | I |
| Audit register | I | C | R | A | C | C |
| Return and wipe | C | R | R | A | I | C |
| Dispose and certify | I | C | R | A | C (write-off) | C |
| Report lost or stolen | R | R | C | A | I | R |

---

## 10.14 KPIs

| KPI | Example Target |
| --- | --- |
| Register accuracy at audit | 98% or better |
| Assets with a signed acceptance form | 100% |
| Disposals with certificate on file | 100% |
| Leaver equipment returned by last working day | 95% or better |
| Time from approved request to delivery | Within agreed SLA |
| Assets past refresh age | Below agreed percentage |
| Lost or stolen assets reported within 24 hours | 100% |
| Licence utilisation at renewal | 85% or better |

Review these in the monthly service review described in [Document 08](08-governance-roles-and-kpis.md).

---

## 10.15 Related Documents

- [Service Request Management](01-service-request-management.md): how asset requests enter the system
- [Procurement and Vendor Onboarding](02-procurement-and-vendor-onboarding.md): buying, quotes, and vendor checks
- [Incident Management](03-incident-management.md): faults and security incidents
- [Joiner, Mover, Leaver and Access](06-joiner-mover-leaver-and-access.md): issuing and recovering equipment
- [Governance, Roles, KPIs and Review](08-governance-roles-and-kpis.md): reporting and review
- [Security Incident Management](11-security-incident-management.md): lost devices, compromised accounts, data exposure
- [Service Level Management](13-service-level-management.md): targets for requests and reporting

---

*Document owner: IT Operations Lead / IT Service Owner*
*Version: 1.0.0*
*Last reviewed: November 2026*
*Review cycle: Every 6 months*

[← Previous: 09 End-to-End Process Flows](09-end-to-end-process-flows.md) | [Back to README](../README.md) | [Next: 11 Security Incident Management →](11-security-incident-management.md)
