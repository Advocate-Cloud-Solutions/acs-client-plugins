# Frontline datasets

All come from the Frontline Director connector's `get_datasets` (pass `names`), except the live feed. Each answer carries `rows`, `rowCount` and `builtAt`. Rows with a `period` field hold several windows: `yesterday`, `7d`, `month`, `30d`, `90d` (not every dataset has every window).

| Dataset | What one row is | Useful fields |
|---|---|---|
| (tool, not a dataset) live_snapshot from Frontline Live | The floor now | asOf, inboundWaiting, inboundLongestWaitSec, outboundReady, outboundPending, agentsLoggedIn, agentsByState, queues[] (queue, waiting, longestWaitSec, onCall, available), agents[] (agent, state, minutesInState), campaigns[] |
| rt_summary | Today so far, hourly snapshot | asOf, callsWaiting, longestWaitSec, agentsLoggedIn, agentsAvailable, inboundOffered, serviceLevelPct, answered, abandoned, pendingDispositions |
| rt_agents | Each agent at the hourly snapshot | agent, state, minutesInState, hoursLoggedIn, callsHandled, talkSharePct, pendingDisposition |
| rt_queues, rt_outbound | Queues and outbound campaigns today | queue, waiting, inbound, presented, answered, abandoned, serviceLevelPct; campaign, ready, pending, active, completeToday |
| team_periods | Team, per period | period, occupancyPct, utilizationPct, availablePct, pausedPct, breakMinPerDay, lunchMinPerDay, awayMinPerDay, wrapSecPerCall, calls, loginHours, agents |
| agent_periods | Agent, per period | agent, period, loginHours, calls, ahtSec, occupancyPct, engagedPct, availablePct, breakMinPerDay, lunchMinPerDay, awayMinPerDay, wrapSecPerCall |
| queue_periods | Client line, per period | queue, period, offered, answered, slaPct, abandonPct, asaSec, ahtSec |
| missed_calls | Answer speed and give-ups | key (for example `7d|summary`), slaPct, slaPctWithoutQuick, abandoned, quickHangups, waitedAbandons, otherInboundCalls; wait buckets; each give-up with timeEt, queue, waitS |
| after_call | Inbound calls per agent with talk and after-call seconds | agent, period, inboundAnswered, talkSec, afterSec, afterPct |
| outcomes, outcome_agents, outcome_firms | Intake dispositions by period | outcome, calls, pct; agent or firm, agreementSent, noDispositionPct |
| outcomes_buckets_* | Each caller once, best outcome, 90 days | firm or agent, intakes, b0 (retainer signed) to b8, signedPct, closedPct |
| sc_totals, sc_agents, sc_cards, sc_questions, sc_agreement | ACE New Intake scores, split by era (before or after 10/29/2026) | era, calls, avgScore, lowScores; question, scored, zeroPct; fullCreditPct |
| firm_rules, firm_rules_audit | Each firm's intake rules from Turnkey; maintainability findings | firm, status, completenessPct, missingEssentials, rules, caseTypes; area, priority, finding, recommendation |
| staffing, staffing_shifts, staffing_leads, staffing_meta | Staffing plan | agent, shift, role, score, cutCandidate, reason; shift, recommendCut, intake |
| shift_*, util_hourly* | Utilization and occupancy by shift, day and hour | shift, utilPct, occPct, neededPeakAvg, surplusAvg, approvedPts, unapprovedPts |
| x90_days, x90_agents, x90_queues | 90-day RingCX exports | date, utilizationPct, occupancyPct, ahtSec; agent and queue totals |
| ivinex_daily, ivinex_match, ivinex_missing | Ivinex integration checks | daily match rates and missing records |

If a field is not where this table says, read the row's keys and use the closest match, and say which field you used.
