# From scratch to launch

[Case study home](../README.md)

This is the build from the product owner’s perspective. Dates come from the original project summary, dated screen notes, integration reviews and subsequent release checks. The sequence matters. The December planner redesign depended on identity, attendance and schedule history already being in place.

## August 2026 · Start with the team’s working day

I started with the roster the team already used. People covered mornings, evenings and nights. They sometimes worked two blocks in one day, or worked after midnight on the same operational shift. A calendar that reset at midnight would split a shift and could put activity against the wrong day off.

The first decision was to define the business day as **6 AM to 6 AM in Dhaka**. Six four-hour blocks over seven days provided a weekly pattern. The first build connected that pattern to a member record, individual feature access and a history of administrative changes. A signed-in member needed to see their own information. A manager needed to see the people they managed. An administrator needed a way to maintain accounts and explain changes later.

The initial build ran over **15–16 August** and went live on the 16th. It used server-rendered PHP and a relational database on the existing hosting setup. Email-link sign-in, a weekly schedule, permissions and the audit log formed the foundation. An initial spreadsheet importer and name mapping brought existing records into the portal. The later automated feeds grew out of that manual step.

### What went into the first release

| Question at the start | First product decision | What it unlocked later |
| --- | --- | --- |
| Who belongs to the team? | Create an administrator-managed member record with a Team ID and reporting relationship. | Attendance, approvals and integrations could refer to the same person. |
| When was someone expected? | Capture recurring coverage and keep on-call duty visible. | Dated exceptions could be added without starting the planner over. |
| Who may change a record? | Distinguish members, managers and admins, then apply feature permissions within those roles. | A manager could handle team requests while sensitive administration stayed restricted. |
| How can a correction be explained? | Keep a history of administrative changes. | A reviewer could trace a change in an account or schedule instead of relying on a chat recollection. |

The first release also gave people a place to request documents and route decisions to the appropriate reviewer. Salary requisitions, document requests, and issued documents are different pieces of work. Later iterations narrowed what those screens promised while the underlying processes matured.

## September · Make identity, time and history agree

**6–10 September.** Linking people to Slack made it possible to present attendance by team and individual. An early importer also needed a correction for overlapping sessions. The schedule acquired effective dates, the profile gained a timeline, and password sign-in joined the original email-link flow. Reporting lines became editable, so review scope could follow the organization. A deployment overlap during this period led to a practical change in release practice. Each update was compared with the running version before publication.

**25–26 September.** I kept Slack as the place where the team recorded arrivals and departures. Google Sheets and Apps Script carried those events into the portal. A historical import exposed a failure that a green sync indicator could miss. Some valid punches appeared in a different message format and disappeared from individual histories. The import handling was corrected and affected dates were rebuilt. Reports also needed to show someone who had worked on an otherwise unscheduled day.

**27 September.** Leave followed a separate path. Members made requests in the existing Slack workflow, approvers responded there, and the resulting spreadsheet rows fed the portal. Balances were expressed in hours. Keeping a single point of entry avoided asking members to file the same leave twice. The approval decision also had to survive the handoff from Slack to the sheet for a balance to be trustworthy.

## October · Test the whole workflow

The portal could read the leave sheet even when a new decision was failing to reach it. Restoring the Slack workflow’s Google connection repaired that upstream step. The portal’s leave action took members to the familiar Slack intake. The repair shifted attention to the entire path from request to balance. A successful import could verify only the last step.

A visual refresh introduced light and dark themes and a read-only role preview. Salary was kept admin-only while its scope was being settled. Document requests continued through the request queue. Placeholder document cards were removed so the screen reflected what a member could actually do. Profiles also gained editable timeline entries.

## November · Make onboarding repeatable

Admins gained clearer control of Team IDs and a way to link a new joiner’s Slack activity from the directory. An unambiguous match could be linked automatically. When the match needed judgment, an admin could choose the account explicitly. Linking could bring earlier activity into the member’s history, including punches recorded before the portal account was ready.

This was an important change in who could operate the system. A new joiner with missing hours became an issue an administrator could investigate from the portal. Correcting the identity link no longer depended on someone adjusting totals by hand.

## December · Connect schedules, extension administration and salary requests

| Date | Build step | Why it mattered |
| --- | --- | --- |
| 1–4 Dec | A standalone shift-planner prototype explored the departmental board. A review compared its screens with the live portal, then the design was brought into the existing application. | The prototype made layout choices easy to test. The comparison identified working approvals, exports and editing tools that a visual replacement could have lost. |
| 5 Dec | Long special plans gained horizontal scrolling and full-range printing. The planner distinguished recurring and special coverage, retained effective history and clarified the on-call row. Performance checks used fixed test schedules. | A supervisor could review an exception from beginning to end, and a later reviewer could still determine which plan governed an earlier date. |
| 6 Dec | Dashboard information moved into My Profile. Personal details gained an explicit edit action. Admin account management moved into Team Directory. Team ID sign-in, stored nicknames and separate roster and clocked-in feeds connected identity across tools. | Members had one starting point. Integrations could ask separately who belonged to the team and who appeared clocked in. |
| 6–7 Dec | UHE message counts were brought into the portal from Supabase. Release publishing brought the extension package, release notes, download link and version reporting into one admin workflow. | Operations could inspect message volume and distribute an extension update from the same portal. |
| 8 Dec | Portal admins gained control over extension invitations, pause and resume. Portal revocation was linked to UHE. Message Traffic, Extension Access and Releases became three tabs under UHE. | Offboarding covered both systems, and the portal could show when the extension service had acknowledged a change. |
| Mid-Dec | I kept weekdays across the regular board and turned the special plan so each date had its own row. I put on-call coverage in the last column. The print view gained orientation, paper size, scale and range controls. | A supervisor could scan all the coverage for one date or print just the dates needed for a handover. |
| Mid-Dec | Members gained a private iCalendar subscription in My Schedule. The feed follows published assignments, including on-call duty. | A member could add the link once. Rescheduled and cancelled shifts then reached their calendar when it next refreshed. |
| By 18 Dec | Salary gained reusable payment details, addable credits, advance recovery and a requisition PDF. Admins review each payment-detail change and maintain the payer record. | Members could prepare the figures once while Finance continued receiving the PDF and response together in its original Google Form. |
| 19 Dec · tested | The team moved the currency selector into the invoice heading and carried each advance's original currency through approval, disbursement and recovery. | A teammate paid in rupees can see the amount Finance will receive. Payroll can still reconcile an installment against the amount and currency originally advanced. |
| 22 Dec · deployed | We released the multi-currency invoice editor and verified the currency selector on the live portal. | Members can now prepare requisitions in any of 155 supported currencies. The amount fields follow the precision of the currency they choose. |

The next chapter traces the direction of each integration and explains which system answers each operational question.

[How the systems connect →](02-system-integration.md)
