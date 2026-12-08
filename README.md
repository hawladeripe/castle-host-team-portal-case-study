# Castle Host Team Portal

A case study in building an HR and operations portal for a hospitality team that works around the clock.

At 2 AM on Wednesday, a member finishes a shift that began on Tuesday. Which day owns the hours? Was the member expected to work? Would the answer change if a manager published a new schedule on Thursday? These questions shaped the portal more than any choice of technology.

![Illustrative night shift. A 10 PM Tuesday to 2 AM Wednesday shift contributes four hours to Tuesday’s business day, which ends at 6 AM Wednesday.](figures/overnight-shift.svg)

## The project

The team already logged attendance and requested leave in Slack. Schedules, leave responses and attendance history lived in spreadsheets. The work was familiar. The difficulty was relating a chat identity, the schedule valid on a past date and the hours actually worked without asking a member to enter the same information again.

Castle Host launched the first portal on **16 August 2026**. By December, members had a profile with their work overview, managers could plan exceptional coverage and review team hours, and admins could manage the companion Unified Helper Extension (UHE) from the portal. The underlying application is proprietary. This public edition contains an original project narrative, a conceptual system map, a fictional walkthrough and selected test results.

## Read the case study

| Chapter | What it covers |
| --- | --- |
| [01 · From scratch to launch](docs/01-build-journal.md) | The August build and release, September feeds, October workflow repairs, November onboarding and December integrations |
| [02 · How the systems connect](docs/02-system-integration.md) | The job of Slack, Google Sheets, Apps Script, the portal, the Data API, Supabase and UHE |
| [03 · One member through the system](docs/03-member-journey.md) | A fictional onboarding, an overnight shift, a special schedule, an attendance review and eventual offboarding |
| [04 · Decisions, evidence and limits](docs/04-decisions-and-results.md) | Interface tradeoffs, access checks, measured test results and what remains unmeasured |

## Three outcomes

- **Historical attendance can be explained.** The reviewer can distinguish the plan in effect, recorded work and leave. A newer plan can take effect without rewriting what a member was expected to do last week.
- **Managers can read a whole special schedule.** Long plans scroll within the table. The print view covers the full plan, including dates outside the screen. Shift colors and an explicitly labeled on-call row make the table easier to follow.
- **Admins have one destination for UHE.** Message Traffic, Extension Access and Releases share a single navigation entry. A portal account revocation also starts revocation of linked extension access, with a visible pending state until confirmed.

A 30-day benchmark reduced attendance-report database reads from **154 to 6**, with the same output rows. Its scope, method and limitations are documented in the [evidence chapter](docs/04-decisions-and-results.md).
