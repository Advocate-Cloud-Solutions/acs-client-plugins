---
name: fix-plan
description: Builds a written plan to fix the call center from the director's own Frontline numbers - what is broken, why, what to do in the next 30 days, who owns it and how she will know it worked. Use for "make a plan to fix the call center", "what should we fix first", "build my 30-60-90", "turn these numbers into a plan", "plan for the next month", or "prep a plan for leadership".
---

# Fix plan

Produce one plan the director can adopt, built only from numbers pulled now. One recommendation per problem, no survey.

## Procedure

1. Pull with the floor-check skill's method: team_periods, queue_periods, missed_calls, agent_periods, after_call (7d, 30d, 90d where offered); outcomes and outcome_agents; sc_totals, sc_questions; staffing_meta, the shift_* and util_hourly* datasets; firm_rules_audit; then run the data_freshness tool. Retry a failed call once and name any source that failed. Never present a failed source as fine.
2. Compare 7 days with 30 and 90. A change of 2 points or less is noise.
3. List every figure past its limit (see the dashboard-guide metrics). Rank by callers affected, then by how long it has run. Lines, hours and shifts before individual people.
4. For the top three, find the cause with the director-advice playbook: what the numbers show, what they cannot show (attendance, schedules people asked for, languages, tenure, pay), and the one fact she must confirm.
5. Write the plan in the shape below. Dates MM/DD/YYYY, times 12-hour am/pm. Plain language.

## Decisions to settle

Carry these into every plan as "Needs a decision" until she closes them. Read her current answers from project knowledge first and drop any she has settled.

| Decision | Why it matters | Who settles it |
|---|---|---|
| Does RingSense replace ACE scoring or run beside it? | Changes where coaching leads and the under-7 flag come from | Her with Jason Adams |
| Which utilization target and which definition (the plugin shows 75% on the Frontline limits; leadership may use another) | Every utilization red or green depends on it | Her with leadership |
| How many breaks, how long, written down | Away and break limits cannot be enforced without it | Her |
| How the leads split the live work (uneven call load between leads) | Coverage and coaching time | Her |
| Intake tiers and the KPIs for each | Needed for routing intakes to the strongest agents | Her with leadership |
| Go-live answers from firms waiting on them | Gates firm rules and routing | Account managers |

Candidate fixes she has raised, each to be tested against the numbers before it goes in the plan: route intakes to the strongest intake agents, split reception and intake queues, a written break schedule, and a firm information page agents can use during a call.

## Output

```
Plan to fix the call center: <MM/DD/YYYY> to <MM/DD/YYYY>

Headline: <one sentence: the main problem and the main fix>

| # | Problem (her numbers) | Cause | Fix | Owner | Date | Check it worked (figure, target) |

Next 30 days: <3 to 5 actions in order>
Next 60 and 90 days: <what comes after, and what it depends on>
Needs a decision from her: <people decisions and anything the data does not cover>
What the data does not cover: <list>
Risks: <one line each>
```

## Rules

- People decisions are hers; give the evidence, not the verdict.
- ACE scores are a coaching lead. Listen to calls (by ACE call ID prefix) before acting.
- Never quote caller names, numbers or transcript text. Use the call-review skill to check one call.
- If a figure looks wrong (occupancy over 100%, answered above offered), leave it out and say so.
- Offer to save the plan as a document and to draft the leadership summary with the weekly-brief skill. Never send anything for her.
