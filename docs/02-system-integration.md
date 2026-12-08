# How the systems connect

[Case study home](../README.md)

A team roster, an attendance record and a message count each answer a different question. Joining them required agreement about identity, time and which system owned each decision.

## System map

```mermaid
flowchart TD
    A["Slack attendance events"] --> B["Team attendance sheet"]
    L["Slack leave and approval workflow"] --> C["Leave response sheet"]
    B --> D["Google Apps Script feeds"]
    C --> D
    D --> P["Team Portal"]
    P --> O["Authorized Data API consumers"]
    E["UHE in property-management inboxes"] -->|Message counts and versions| S["Supabase"]
    S -->|Reporting data and confirmations| P
    P -->|Access decisions and release notices| S
    S -->|Release availability and access state| E
```

The diagram shows business data flows. It omits hosting addresses, private interfaces and configuration. The portal holds team identity, planning and HR records. Supabase supports the extension. A message count reaching the portal does not imply that every HR record is replicated into Supabase.

## What crosses each boundary

| System or workflow | What moves | What the receiving side can conclude |
| --- | --- | --- |
| Slack → attendance sheet → Apps Script → portal | A member’s clock-in or clock-out and its event time | Once identity is linked, the portal can reconstruct work sessions, attach them to business dates and report the latest recorded attendance state. |
| Slack leave workflow → leave sheet → Apps Script → portal | A leave entry, the person, affected dates and hours | The portal can account for leave represented by the upstream workflow. A reliable approval outcome depends on whether the source captures the approver’s decision. |
| Directory → plans, profiles and reports | Stable team identity, reporting relationship and display name | Someone can appear by nickname on a shift while their assignments and attendance remain attached to the same person. |
| Portal → authorized API consumers | A scoped active roster or a clocked-in list. Both can carry Team ID, name, nickname, work email, department and designation. | A directory consumer can refresh membership. A presence consumer can interpret the most recent attendance signal together with feed freshness. |
| UHE → Supabase → portal | Counts of messages sent in supported property-management inboxes, with time and sender context | Admins can compare volume by business day, shift, person or platform. The reporting requirement is a count. It does not require publishing guest conversations. |
| Portal ↔ UHE services | A release version, notes and download link, or an admin’s access decision and its confirmation | Version reporting distinguishes publication from adoption. The access screen distinguishes a requested change from one the extension service has confirmed. |

## From one import to a repeatable process

The first import established a baseline. Making it repeatable took three additional decisions. Each had a consequence an operator could see.

1. **Give each source an owner.** The directory owns the member record and reporting line. The published plan owns expected coverage. Slack events describe recorded attendance. UHE supplies messaging activity. Conflicts between those records are reviewable facts.
2. **Make corrections repeatable.** After historical events are linked or a source entry is corrected, rebuild the affected business dates. Running the same import again should leave the same totals. This made it practical to repair history without adding duplicate time.
3. **Give the operator evidence of delivery.** A last-sync time helps explain a stale clocked-in list. A last-reported version helps explain why an older extension still appears. A pending access decision identifies an offboarding step awaiting acknowledgement.

## Attendance and leave

The attendance bridge kept the team’s existing clock-in habit and gave the portal a history it could reconcile. A repeated import for the same business day must produce the same hours. A corrected source event may change the total. These are different outcomes even though both start with another delivery from the sheet.

The two feeds also have different meanings. A clock-out helps close a work interval. A leave row records something about an approval workflow. Early reviews found that the sheet could record a response without preserving the distinction between an approval and a decline. That experience made the meaning of an imported field as important as its delivery. The case study does not claim the source decision was subsequently backfilled for every historical record.

## Property-management messaging

UHE works alongside **Guesty, Hospitable and Hostaway**. It records message activity for the reporting flow. The portal reads aggregate counts from Supabase and groups them on the portal’s business-day boundary. No direct portal connection to each inbox is needed for this report. If a sender cannot be linked to a portal member, their traffic can remain visible under an unmatched grouping. A similar-looking name is insufficient evidence for assigning their activity to somebody else.

## Access, releases and freshness

- **Access.** An admin can invite or pause an extension user independently of the person’s portal work. Suspension, offboarding or deletion of a portal account initiates revocation for the linked extension identity. A pending change remains visible and can be retried. Once confirmed, access to live extension data is blocked on the next protected request.
- **Releases.** The admin stages a package and publishes the version. An older extension checks for a newer release and can show the portal download link. Publication, notification and installation are three separate events. The last reported version helps an admin tell them apart.
- **Data API.** An active account can be off duty. A clocked-in result is based on the latest qualifying punch in a recent window and can lag a missed or delayed event. A consumer that needs to route work should consider the last attendance sync alongside the result.

[One member through the system →](03-member-journey.md)
