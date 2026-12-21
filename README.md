# Castle Host Team Portal

A case study in building an HR and operations portal for a hospitality team that works around the clock.

At 2 AM on Wednesday, a member finishes a shift that began on Tuesday. Which day owns the hours? Was the member expected to work? Would the answer change if a manager published a new schedule on Thursday? These questions shaped the portal more than any choice of technology.

![Illustrative night shift. A 10 PM Tuesday to 2 AM Wednesday shift contributes four hours to Tuesday’s business day, which ends at 6 AM Wednesday.](figures/overnight-shift.svg)

## The project

The team already logged attendance and requested leave in Slack. Schedules, leave responses and attendance history lived in spreadsheets. The work was familiar. The difficulty was relating a chat identity, the schedule valid on a past date and the hours actually worked without asking a member to enter the same information again.

Castle Host launched the first portal on **16 August 2026**. By **18 December**, members could see their work overview, subscribe to published shifts and prepare a monthly salary requisition. Managers could plan exceptional coverage and review team hours. Admins could approve payment-detail changes and manage the companion Unified Helper Extension (UHE). The underlying application is proprietary. This public edition uses a conceptual system map, a fictional walkthrough and selected test results.

## Read the case study

| Chapter | What it covers |
| --- | --- |
| [01 · From scratch to launch](docs/01-build-journal.md) | The August build and release, September feeds, October workflow repairs, November onboarding and December integrations |
| [02 · How the systems connect](docs/02-system-integration.md) | How Slack, Sheets, Apps Script, the Data API, Supabase and UHE fit together, plus the calendar subscription and Google Form handoff |
| [03 · One member through the system](docs/03-member-journey.md) | A fictional member follows a schedule change into their calendar, works overnight and prepares a salary request before offboarding |
| [04 · Decisions, evidence and limits](docs/04-decisions-and-results.md) | Interface tradeoffs, access checks, measured test results and what remains unmeasured |

## What changed for the team

- **Historical attendance can be explained.** The reviewer can distinguish the plan in effect, recorded work and leave. A newer plan can take effect without rewriting what a member was expected to do last week.
- **A published schedule reaches members in two places.** Managers read special plans one date per row, with shift times across the top and on-call coverage at the far right. They can print a selected range or the whole plan in color. Members can subscribe to their own assignments in Google Calendar.
- **Members can prepare a salary request from their own records.** The portal reuses approved payment details, totals the credits and deductions entered, and generates a PDF. The member attaches it and submits the original Google Form.
- **Admins have one destination for UHE.** Message Traffic, Extension Access and Releases share a single navigation entry. A portal account revocation also starts revocation of linked extension access, with a visible pending state until confirmed.

Multi-currency salary requisitions went live on 22 December 2026. Members choose their pay currency at the top of the invoice. If an advance was issued in another currency, the PDF shows the scheduled installment in its original currency alongside the agreed deduction in the invoice currency.

A 30-day benchmark reduced attendance-report database reads from **154 to 6**, with the same output rows. Its scope, method and limitations are documented in the [evidence chapter](docs/04-decisions-and-results.md).
