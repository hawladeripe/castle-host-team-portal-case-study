# Decisions, evidence and limits

[Case study home](../README.md)

## Decisions that changed the product

| Decision | Reason | Tradeoff |
| --- | --- | --- |
| Keep attendance and leave entry in Slack | Members could keep using established team routines. The portal could add history and reporting without double entry. | A portal that displays current data still depends on an upstream workflow and a successful sync. Freshness and identity mismatches need to be visible. |
| Keep the schedule that applied on each business date | An off day and an absence can look identical in an empty punch log. The assignment in effect supplies the missing context. | Publication must distinguish a draft, a future-effective plan and a historical plan. |
| Use short names for reading and stable IDs for matching | A full name is cumbersome in a dense schedule. Nicknames are meaningful to colleagues but can be duplicated or changed. | Onboarding collects both identity and presentation data. Ambiguous matches require a human decision. |
| Give weekly plans, special plans and printouts layouts suited to their use | Weekdays across the top make a recurring pattern easy to compare. On a special plan, a date per row keeps a single day’s staffing together. | Paper size, orientation and the selected date range can change page breaks. Each combination needs a check for clipped assignments. |
| Put the dashboard in My Profile and extension tools under UHE | The member’s overview and profile share an audience. Extension reporting, access and releases share an admin audience. | Each tab still needs its original permission checks and direct link. |
| Acknowledge access changes across systems | Removing a portal account should end access to the companion extension. The extension service can occasionally be unavailable. | Operators need a pending state and retry behavior. A successful portal save cannot by itself prove remote revocation. |
| Keep the final salary submission in the existing Google Form | Finance already receives each response with its invoice attachment. | The portal can prepare the amounts and PDF. The member still completes the upload and gets confirmation from Google. |
| Record the currency of each invoice and advance | Team members are paid in different currencies. A country or currency symbol alone cannot establish the agreed denomination. | Members enter an agreed equivalent when payroll recovers an advance in another currency. |

## What the performance tests measured

These figures come from an isolated comparison using the same inputs before and after each change. They count work done by the software. Production page-load time, staff productivity and business savings were outside the experiment.

| Operation | Test conditions | Before | After | Correctness check |
| --- | --- | ---: | ---: | --- |
| Build an attendance log | 30 business days, two shifts per day | 154 database reads | 6 reads | All 60 result rows matched. |
| Build an individual-hours report | Same 30-day schedule | 94 database reads | 5 reads | All 30 result rows matched. |
| Select a person on the shift board | Seven-day board with 70 assignments | 70 assignment elements rebuilt | 0 rebuilt | Selection still highlighted that person. Placement, clearing selection, autosave and undo were also exercised. |

Fetching the schedules for the entire reporting period removed repeated lookups within the day-by-day calculation. On the shift board, selecting a person changed only the highlight. Rebuilding assignment controls made sense after an edit, but selection alone had no effect on who worked when. A second reporting fixture included a mid-month change, approved leave and work recorded on a day off to catch cases that a uniform schedule would miss.

## What the workflow checks established

| Check | Evidence |
| --- | --- |
| Effective plans | Test scenarios covered the day before a special plan, both ends of its date range and the recurring plan’s return afterward. They also covered a draft, an unassigned member and an unrelated plan. |
| Attendance classification | Report and export checks preserved hours worked on a day off, separated off days from absences and avoided finalizing an absence for the current business day. |
| Printed schedules | Twelve PDF configurations covered portrait and landscape, selected dates or weekdays, and several scaling choices. Checks counted assignments and half-day marks, verified the printed colors and headings, and looked for clipped text. A separate long-plan fixture covered 45 days. |
| Personal calendars | Two fictional members received distinct feeds. Checks covered a draft edit, a published move, a cancellation, an overnight shift and link revocation. Calendar refresh timing depends on the subscriber. |
| Salary requisitions | On the live host, adding and removing a custom credit updated and restored the total. A separate synthetic PDF check produced BDT 48,900 after the second of three advance installments. These checks exercised preparation through PDF generation. The member completes the final submission in Google. |
| International salary requests | In isolated tests, KWD 1.001 split into recoveries of 0.333, 0.333 and 0.335. Japanese-yen form amounts used whole units. PKR and LKR retained two decimals. A second recovery confirmation left the balance unchanged. A submitted KWD invoice retained its original PDF after the member selected another pay currency. |
| Live currency selector | On 22 December, the released editor offered 155 currencies. Selecting JPY set the amount increment to 1. Selecting KWD changed the increment to 0.001 and updated the invoice labels. |
| Role boundaries | Role-based route checks exercised admin access, manager and member denial on extension administration, and per-admin feature exceptions. Direct links and filtered traffic views were checked after the three UHE screens became tabs. |
| Extension access | Isolated checks exercised grant, pause, resume, revocation and retry. A production delivery check confirmed one acknowledged change and zero pending at that moment. This was a point-in-time check. |

## Releasing changes on a working portal

The visual prototype was evaluated against existing jobs before its design was carried into the portal. For example, a polished weekly board could display names while losing the ability to approve a schedule proposal, export the full range or restrict a manager to their team. Those were separate acceptance checks. The team used isolated test data for changes that would otherwise alter a person's record.

For the tab consolidation, the existing page addresses were preserved. The test opened each address, checked the highlighted tab, followed a filtered traffic view, and repeated the visit with different permissions. The hosting deployment confirmed that the updated files were installed. This approach let a small navigation change ship independently of the extension service.

## What I would measure next

1. **Can a supervisor explain an overnight result?** Give a supervisor a fictional special schedule with a day off, a worked night and an incomplete punch. Record which cases they classify correctly and where they look for evidence.
2. **How stale can a presence answer be during a normal working week?** Compare the event time, the last successful import and the time the consumer saw the change. Report a distribution of delays. A recent API response alone says little about upstream freshness.
3. **How quickly do releases and revocations reach clients?** For releases, compare publication with the next version report. For access changes, compare the time requested with the first confirmation. Separate users who have yet to open the extension from failed deliveries.
4. **What did the user experience gain?** Measure first meaningful display on representative phones and laptops, shift-selection response and time to prepare a full printed roster. The database-read benchmark supplies a technical baseline for a different question.
5. **Does the salary workflow reduce rework?** Measure preparation time and count requests Finance returns for a missing attachment, incorrect amount or out-of-date payment details. Use aggregate counts to keep the review independent of individual pay.

## Evidence behind this edition

The chronology draws on the dated project summary, screen histories and onboarding notes. Integration descriptions were cross-checked against the feed review and later portal changes. Numerical comparisons come from the isolated performance review and saved fixture results. The walkthrough and figure were created specifically for this public edition. Production records, screenshots, implementation files and deployment instructions remain private.

[Back to the case study](../README.md)
