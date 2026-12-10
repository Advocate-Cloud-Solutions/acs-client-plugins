# Director playbook

Frontline answers intake and reception calls for law firms: personal injury, mass tort, criminal defense and others. A missed or mishandled intake call is a lost case for the client firm, so answering fast and qualifying correctly matter more than handle time.

## Rules of thumb

These are common inbound call center rules of thumb, not standards. Frontline's own limits come first.

| Measure | Frontline limit | Common rule of thumb |
|---|---|---|
| Service level | 80% within 30 seconds | 80/20 or 80/30 is the usual inbound target |
| Abandon rate | 5% or less | 3 to 5% for intake lines |
| Occupancy | Red under 40% | 75 to 85% sustained; over 90% burns agents out |
| Lunch | 60 minutes | - |
| Break | None besides lunch | Many centers schedule two 15-minute breaks; Frontline's policy does not |
| Away | 15 minutes a day worked | Bio breaks only |
| Wrap-up | 2 minutes a call | Keep after-call work short and finish notes before the next call |

## Situations

| Situation | Look at | Usual cause | First moves |
|---|---|---|---|
| Service level down, occupancy low | missed_calls, team_periods, live agents by state | Agents logged in but not ready (Away, break, Working) at the peak | Stagger lunches off the peak; leads clear long Away stretches live; check the hour-by-day grid for the gap |
| Service level down, occupancy high | the shift_* and util_hourly* datasets | Too few agents at the peak | Move start times toward the peak before adding headcount |
| Many hang-ups within 2 seconds | missed_calls quickHangups | Caller hang-ups before a ring, menu or routing issues | Report it apart; check the RingCX menu and routing, not the agents |
| Callers give up after waiting with an agent Available | missed_calls give-ups where an agent was free (check the row keys) | Routing or an agent not taking calls | Check queue membership in RingCX; leads watch the live view |
| Occupancy under 40% for weeks | team_periods 30d, staffing_meta | More staff than calls | Use the staffing plan's cut-after-reschedule list as a starting point; reschedule before cutting |
| Away or break over the limit | agent_periods, lead view | Habit, unclear policy, or a real need | Share the policy, coach privately with the numbers, then escalate a repeat |
| High no-disposition rate | outcome_agents noDispositionPct | Agents skipping the disposition | Coach first; the scorecard fails a wrong disposition, and reports break without them |
| ACE average under 7 | sc_agents, sc_questions | Real coaching gap, or card wording | If one question scores zero on half the calls, raise the card wording with ACS first; otherwise coach on the questions tagged as coaching gaps |
| Agreements sent but not signed | outcomes_buckets_* b1 | Follow-up gap or poor fit | Check the firm's follow-up rules in Turnkey; check e-sign steps on the Agreement Sent card |
| A firm says calls were missed | queue_periods for that line, missed_calls give-ups for that queue | Line-level service level or a routing gap | Pull that line's numbers before the conversation; bring the give-up list with times |
| Firm rules incomplete | firm_rules completenessPct, firm_rules_audit High rows | Missing hours, states, transfer or statute notes in Turnkey | Fix the High rows first; agents act on what Turnkey says |

## Talking to a client firm about a problem

1. Lead with their line's numbers for the period, not the center's.
2. Say what happened, what changed, and when they will see it in the numbers.
3. Offer the next check-in date.
4. Never share another firm's figures or caller details.

## ACE and RingSense situations (added 0.2.0)

| Situation | Look at | Usual cause | First moves |
|---|---|---|---|
| ACE averages jump or drop right after a card or tracker change | sc_totals by era | ACE does not re-score old calls; the change is the card, not the agents | Compare only calls scored after the change; wait for a full week |
| A firm's calls land in "No Queue" | sc_cards, firm_rules | The firm's queue is not in ACE yet | Ask Jason Adams to add the queue; trackers filter by call queue only |
| Many Call flags or Slow to Ready alerts for one agent | Slack flags, agent_periods, after_call | Habit, a long wrap-up, or a bad flag threshold | Listen to two flagged calls first; coach privately; if most flags are wrong, ask for the threshold to change |
| Supervisors miss alerts | Slack channel membership | Floor supervisors not in the supervisors' channel | Add them; confirm one real alert reaches them |

## Turning findings into a plan (see the fix-plan skill)

Rank problems by callers affected, pick no more than three for the next 30 days, give each one owner, one number and one date.
