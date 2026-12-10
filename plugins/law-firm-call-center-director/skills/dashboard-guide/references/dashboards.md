# Frontline pages

Every page is listed in the **Artifact index** (pinned in her project; the older "Frontline artifact index" of 12/01/2026 is retired). Links and what each page is for are in `references/artifacts.md`. Open pages from the index; her own copies of the director, lead and QA views run on her own Frontline connectors. If she holds an old link to the 11/29/2026 director view, point her to the current one.

| Page | For | Open it when | Data |
|---|---|---|---|
| Director view | the director | Daily: how the last 7 days went against the last 30, who performed, who gave up waiting, which lines are slipping | Nightly from RingCX, Turnkey and ACE; live strip every 2 seconds |
| Lead view | Team leads | Running the floor now: who is not ready and past the limit, queues with callers, pending dispositions, yesterday's agents and queues, firm rules lookup | Live every 2 seconds; hourly snapshot; nightly |
| QA view | QA team | ACE scores since the 10/29/2026 card change, questions missed most, firm results, firm rules | Nightly from ACE exports and Turnkey |
| Frontline Call Center | the director, deep dive | Everything: needs attention, right now, yesterday, 90 and 30 days, ACE scores, one agent's card, retainers, firm rules, staffing plan, definitions | Hourly and nightly jobs push data into the page; live strip needs the Frontline Live connector |
| Agent Console (RingCX) | Leads and supervisors | Watching the floor live and handling calls: sign in at https://engage.ringcentral.com with RingCX credentials; people with both Agent and Admin rights choose the Agent tile | RingCX live |
| Pulse Check, November 2026 | Monthly review | The month: minutes with nobody free, long waits, callers who gave up, each person's month, lines | Fixed data for 11/01 to 11/28 |
| Staffing Plan | Planning | Headcount against call volume (the 09/2026 analysis) | Fixed |
| QA Model, QA Edit Breakdown | QA process | How the AI score and the QA review fit together; what QA changed and why | Fixed |
| ACE Supervisor Hierarchy | ACE setup | Director, supervisor and agent reporting lines in ACE | Fixed |
| RingCX Routing Planner | Routing | Queue groups, queues and agent groups, client first | Fixed |
| Ivinex pages | Integration | Findings, fix plan and health of the Ivinex link | Fixed or public |
| Platform Fit, Data Playbook | Background | Stack comparison; where every Frontline number comes from | Fixed |

## Tabs on the director view

| Tab | Shows |
|---|---|
| Summary | One-sentence summary of the week, copy button, the week at a glance tiles |
| People | Agents ranked by calls per logged-in hour (top three starred), after-call time per agent, team leads apart |
| Missed calls | Callers who gave up by how long they waited, every caller who waited over 2 seconds and hung up |
| Lines and outcomes | Each client line by service level; intake outcomes by how agents closed them |
