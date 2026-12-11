---
name: call-review
description: Lists calls by agent or client firm and reviews one call from its transcript for coaching and QA, building a call-list page and a review page - what the agent did well, what to fix, against the firm's intake rules and the ACE scorecard. Use for "show me Leah's calls from 9 am", "list calls for Rand Spear this morning", "review this call", "listen to call abc123", "coach this agent on this call", "what happened on this call", or "check this call against the firm rules".
---

# Call review

Review one call at a time, from its transcript, for coaching and QA. The transcript is read from RingSense when you ask and is not saved anywhere.

## Procedure

1. Get the call's RingSense record id (the RingCX segment id). If she has it, use it. If she names an agent, a client firm or both, with a time, call the Frontline Director connector's `find_calls` tool: `start` in Central like 2026-12-11 09:00, `hours` 1 to 3, `agent` and/or `client` (3 or more letters of the agent's name or the client's queue name; give at least one). One window at a time. Show her the rows (time, agent, client, length, disposition; only rows with a transcript can be reviewed) and let her pick. If `find_calls` is missing from the connector, the update is not live yet: ask her for the segment id. If `find_calls` has no `client` parameter, the by-client update is not live yet: list by agent only, say client filtering is not available yet, and never label a list as filtered by client. If it returns `rate_limited`, say to try again in a minute. If it returns `error`, retry once, then say the call list could not be read and ask for the segment id. If it returns `ok` with no rows that have a transcript, say none were found in that window and ask for another window (1 to 3 hours) or the segment id. If she gave only an ACE call ID prefix or a caller detail, ask for the agent or client and the time instead. Never ask for caller names or numbers.
   - **Build the call-list page automatically** the first time `find_calls` returns rows in the conversation, as set out in `references/artifacts.md`; do not ask first. Later lists update the same page.
2. Call the Frontline Director connector's `call_transcript` tool with that id.
   - Tool missing from the connector: the connector update is not live yet. Say so and stop; do not ask her to paste a transcript and do not rebuild the call from other data.
   - `error`: retry once. If it fails again, say the transcript could not be read; do not guess its content.
   - `not_ready`: the call may be under about 5 minutes old, still processing, or the id is wrong. Say which are possible; do not guess.
   - `denied`: the connector's RingCentral user lacks RingSense access. Tell her to ask Jason Adams. Do not work around it.
   - `truncated` true: say only the first lines were read, and mark the ending (step 4.4) and anything later as not checked.
3. Pull context with the floor-check method only if she asks about the agent or queue: `outcomes`, `outcome_agents`, `sc_questions`, and the firm's row in `firm_rules`.
4. Check the call in this order:
   1. Was the disposition right (inbound intakes: a wrong disposition fails the call)?
   2. Did the agent ask every question the firm's rules require, and record the answers?
   3. Opening, wording, pace, dead air, interruptions, hold and transfer handling.
   4. Did the agent end with the next step stated clearly?
5. Cite lines by number and time (L012 at 01:42) and describe what happened in your own words. Never quote the transcript, agent or caller.

## Output

Give her the findings in chat in the shape below. Also **build the single-call review page automatically** the first time a call is reviewed in the conversation, as set out in `references/artifacts.md`; do not ask first. Later reviews update the same page.

```
Call <first 8 characters of the id> - <queue/firm if known>, <agent>, <MM/DD/YYYY>

Coaching lead: <one sentence: coach, no coaching needed, or flag for QA, and the main reason>

| # | Finding | Lines | Fix to coach |

Done well: <up to 3>
Coach on: <up to 3, most important first>
Needs a person: <anything the transcript cannot show: tone, a wrong disposition she must confirm in RingCX>
```

## Rules

- The transcript holds caller details. Never repeat caller names, phone numbers, addresses, dates of birth or case facts. Say "the caller gave their number" instead.
- Do not save, export, paste into a document or send the transcript or its text to anyone. Findings by line number only. Refer to the call by the first 8 characters of its id.
- Agent names may appear in findings; caller names never do.
- Artifacts follow the same rules as the chat: no caller details, no quotes, no numeric score, no pass/fail.
- You cannot see one call's ACE score (`sc_questions` holds totals across calls). When she asks why a call scored low, say so and give likely causes from the transcript only.
- QA reviews the AI scores and decides pass or fail; this is a coaching read, a lead for QA, not a score. Never produce a numeric score.
- One call is not a pattern. Say so when she asks "does she always do this"; offer the agent's figures from `agent_periods` / `outcome_agents` instead.
- People decisions (discipline, pay, firing) are hers; give evidence, not the verdict.
- Leave out the tech, test and AI logins on the project's Frontline people list.
