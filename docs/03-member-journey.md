# One member through the system

[Case study home](../README.md)

**Illustrative walkthrough.** River is a fictional team member. Every assignment, time and count below was invented for this case study.

## 1. Join the team

An admin creates River’s member record, assigns a Team ID and reporting manager, and records the nickname River uses on the shift board. River can use the Team ID to sign in. The admin links the Slack identity used for attendance. If River posted a punch before onboarding was finished, the link allows that earlier event to be included in the right history.

River opens **My Profile** to see a work overview and can read personal details without being dropped into an edit form. An explicit edit action makes the transition clear. Authorized admins can also correct a team member’s personal details.

## 2. Publish an exception

River normally covers Tuesday evenings on the recurring reservation plan. A supervisor prepares a ten-day special schedule. The draft can be reviewed while the published routine remains in effect. In the example, the new plan moves River’s Tuesday shift to **10 PM–2 AM** and leaves Thursday free.

Once published and effective, the special schedule takes precedence over the recurring reservation plan for the covered dates. Other independent plans keep their own scope. The date columns scroll inside the schedule table. For a printed handover, the full date range and color cues are carried into the print layout.

## 3. Work across midnight

| Local time | What happens | How the portal interprets it |
| --- | --- | --- |
| Tuesday, 6 AM | Tuesday’s business day opens | The published schedule for Tuesday determines expected coverage. |
| Tuesday, 10 PM | River clocks in through Slack | The attendance feed records the start of a work interval. |
| Wednesday, 12 AM | The calendar date changes | The interval remains part of Tuesday’s business day. |
| Wednesday, 2 AM | River clocks out | The two recorded events support four hours of work on Tuesday. |
| Wednesday, 6 AM | The next business day opens | Wednesday’s coverage can now be assessed independently. |

A manager comparing expected and recorded hours can explain the result without splitting River’s shift into two calendar-day totals. A missing clock-out would leave incomplete evidence. The planned end time alone cannot establish when River actually left.

## 4. Review an off day and an absence

Assume the special plan gives River Thursday off. If the day ends with no work recorded and no other assignment, the manager should see an off day. If River covered a colleague and logged two hours, those two hours still belong in the worked total.

Now assume Friday had an assigned shift, Friday has ended, the feed is up to date and there is neither recorded work nor approved leave. That is a candidate absence. A reviewer can reconcile the effective assignment, linked identity, attendance and leave before treating it as such. An earlier report should still tell this story after the weekly plan resumes.

## 5. Reuse the data without changing its meaning

An authorized directory integration includes River on the active roster throughout this example. A presence integration may include River after the clock-in reaches the portal and remove River after the clock-out arrives. Both can be working as designed while returning different lists.

Suppose River sends nine guest messages during the shift. Message Traffic can put the nine in Tuesday’s overnight coverage and the appropriate platform group. The count answers a workload question. It cannot establish that River worked four hours or that nine guests were served.

## 6. End access

When River leaves, the admin offboards the portal account. The linked extension receives a revocation request. While the extension service has yet to acknowledge it, the portal shows the change as pending. After confirmation, an already signed-in client loses access to live data on its next protected request. The administrator has a way to distinguish a completed offboarding step from one still awaiting delivery.

[Decisions, evidence and limits →](04-decisions-and-results.md)
