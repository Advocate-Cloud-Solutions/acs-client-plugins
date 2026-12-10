# Frontline figures

Times are Central unless a page says Eastern (RingCX stores call times in Eastern). "Day worked" means a day the agent logged in.

## Answering

| Figure | Meaning | Limit | Source |
|---|---|---|---|
| Service level / answered within 30 seconds | Calls that reached a queue and were answered within 30 seconds, over calls that reached a queue; hang-ups count as fails | 80% or more | RingCX, nightly |
| Without 2-second hang-ups | The same with callers who hung up within 2 seconds left out (they hung up before anyone could answer) | 80% or more | RingCX |
| Callers lost before a queue | Callers who leave a firm's phone menu before reaching any queue. They are in no queue figure, so service level can look fine while callers are lost | Not measured by the queue figures; ask Jason Adams for the menu-loss view | RingCX call detail |
| Callers who hung up | Abandons; split into within 2 seconds and after waiting | Abandon rate 5% or less | RingCX |
| Speed of answer | Average wait before an agent answered | Lower is better | RingCX |
| Handle time | Talk, hold and wrap-up per handled call | Compare to the team; no fixed limit | RingCX |
| Calls answered directly | Calls answered without going through a queue; counted apart | - | RingCX |

## Agent time

| Figure | Meaning | Limit | Source |
|---|---|---|---|
| Occupancy / on calls | Time on calls over time ready for calls (available plus on calls) | 40% or more is the red line; low means more staff than calls | RingCX Agent Activity |
| Utilization | Time on calls or working, over logged-in time | Target 75% | RingCX |
| Ready time | RingCX's own "utilization": available, on calls or working, over logged-in time; stays high even when phones are quiet | - | RingCX |
| Ready, no call / available | Logged in and waiting for a call | High means overstaffed for the volume | RingCX |
| Lunch per day worked | Lunch state minutes | 60 minutes | Notion policy 10/04/2026 |
| Break per day worked | Break state minutes | 0: the policy allows no break besides lunch | Notion policy |
| Away per day worked | Away state minutes; bio breaks of up to 5 minutes, about three a day | 15 minutes | Notion policy |
| One stretch (live) | Minutes in the current state | Away or break 5, lunch 60, Training or Working 15 | Lead view |
| Wrap-up / after-call per call | Time after the call before the next one | Over 2 minutes is flagged | RingCX |
| Calls per hour | Calls handled over logged-in hours; short calls rank higher, so check call mix and ACE before naming anyone the standard | - | RingCX |

## Outcomes

| Figure | Meaning | Source |
|---|---|---|
| Agreements sent | Intake calls dispositioned "Intake Completed - Agreement Sent" | RingCX dispositions |
| Appointments set | Calls dispositioned "Appointment Set" | RingCX |
| No disposition | Intake calls closed without a disposition; over 10% of an agent's calls is red | RingCX |
| Retainer signed | A caller's first PandaDoc signature in the last 90 days, each person once | Turnkey (Intake360 Salesforce) |
| Signed %, moved forward % | Retainers over intakes; signed, appointment, evaluation or warm transfer over intakes | Turnkey |

## ACE

| Figure | Meaning | Limit |
|---|---|---|
| ACE average | Final score 0 to 10 on the New Intake scorecards | Under 7 on 5 or more calls is red |
| Since 10/29/2026 | Results split at the 10/29/2026 7:52 pm card change; compare only within one side | - |
| Scored zero | Share of scored calls where a question got 0; 50% or more usually means the card wording needs a look before the agents | - |
| Agreement Sent card | E-sign compliance on calls dispositioned Agreement Sent; its own number, not in the intake average | - |

ACE scores are a coaching lead, not a ranking: audits found the AI's "No" answers right 52 to 69% of the time.

## Staffing

| Figure | Meaning |
|---|---|
| Needed at peak | Agents the busiest hour's calls needed (Erlang C, 80% answered in 30 seconds) plus approved break room |
| Over or short | Agents on the floor at the busiest hour minus agents needed |
| Gap from approved break / unapproved pause | Occupancy minus utilization in points, split into what the 75-minute daily allowance explains and the rest |
| Cut now, cut after reschedule | People a shift can lose without going short; a list to review, not a decision |

## Frontline Flags (Slack alerts for supervisors)

Posted to the supervisors' Slack channel by the RingSense AI QA. They are alerts, not scores. Call-quality alerts never go in a law firm's own call thread.

| Flag | Fires when | Use it for |
|---|---|---|
| Floor alarm | Callers waiting or agents not ready past the limit | Act now on the floor |
| ACE flag | A scored call falls below the ACE limit or misses a key question | A coaching lead; listen to the call first |
| Call flag | An inbound intake of 60 seconds or more, up to 3 a day per agent | Spot-check the call; not a verdict on the agent |
| Slow to Ready | An agent stays out of Ready for 5 minutes after a call | Wrap-up and Away coaching |

Thresholds are the settings of 12/08/2026; if a figure here disagrees with what Slack shows, say the setting may have changed and ask her to confirm.

## Known gaps in the alerts and data (as of 12/09/2026)

| Gap | What it means for her |
|---|---|
| No alert yet for Away over the limit, callers waiting past a limit, or missed calls | Ask for them with an owner per alert; until then the floor-check skill is the only place these show |
| Nightly job can leave multi-day break, lunch and Away blank | Say so at the top of any Away or break answer and use the hourly snapshot or the lead view instead |
| Per-call wrap-up is not available | Per-agent averages come from agent_periods (wrapSecPerCall) and after_call; per-call wrap-up is not in the datasets |
| Team leads cannot see the live supervisor view | Open question: who needs access; ask Jason Adams |
| Meeting notes do not reach the plugin | Paste notes into the chat or save them in project knowledge; the plugin cannot read meeting recordings |
| Credits (the monthly credit goal) are not in the Frontline datasets | She gives the month's credit count; the plugin compares it with the goal in project knowledge |
