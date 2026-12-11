---
name: floor-check
description: Reads the Frontline floor right now and for recent periods from the Frontline Live and Frontline Director connectors, then says what needs action. Use when the director asks "how's the floor", "who's on break too long", "are callers waiting", "how did yesterday go", "how was this week", "who is over on Away", "which line is slipping", "is the data fresh", or any question about current or recent call center numbers.
---

# Floor check

Answer with Frontline's own numbers, pulled now. Never estimate a figure the connectors can give.

## Tools

| Connector | Tool | Use |
|---|---|---|
| Frontline Live | `live_snapshot` | Right now: callers waiting by queue, longest wait, agents by state and minutes in state, outbound leads ready. Refreshed every 2 seconds |
| Frontline Director | `get_datasets` with `names: [...]` | Hourly snapshot and nightly figures; ask for several datasets in one call |
| Frontline Director | `list_datasets` | Dataset names, if one below is missing |
| Frontline Director | `data_freshness` | When each refresh job last ran and whether it worked |

Dataset names and fields: `references/datasets.md`. Limits: the dashboard-guide skill's `references/metrics.md`.

## Procedure

1. Pick the window from the question: now (live_snapshot, plus rt_summary and rt_agents for today), yesterday or 7 days (team_periods, agent_periods, queue_periods, missed_calls), 30 or 90 days (the same with period 30d or 90d, x90_*), ACE (sc_*), outcomes (outcomes_*), staffing (staffing_*, shift_*).
2. Call the tools. If a call fails, retry once, then say which source failed. Never present a failed source as zero or as "all clear".
3. Check freshness: compare `asOf` or `builtAt` to now. Live older than 60 seconds, the hourly snapshot older than 3 hours or a nightly dataset older than 48 hours is stale; say so at the top.
4. Leave out the people on the project's "Frontline people list" (tech, test and AI logins, QA) and show leads apart, never ranked; see `references/people.md` for how.
5. Compare each figure to its limit. Lead with what needs action, then what to watch, then one line on what is fine.

## Output

```
Floor at <time> CT  (live, <n> s old)

Act now
| What | Who or where | Number | Limit |

Watch
| ... |

Fine: <one line>
```

For a period question, add a second table of the headline figures against the prior period (7 days against 30, for example) with the change.

If she wants to watch the floor live or have a lead step in, point her to the RingCX Agent Console (https://engage.ringcentral.com) after the numbers.

Keep names to agents and queues. Never quote caller names, numbers or transcript text. Refer to a call by its ACE call ID prefix. To review what was said on one call, use the call-review skill.

When a figure looks wrong (for example occupancy over 100%, or a queue with answered greater than offered), say it looks wrong and leave it out of the advice rather than reasoning from it.
