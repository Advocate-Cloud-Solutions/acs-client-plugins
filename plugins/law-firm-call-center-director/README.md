# Law Firm Call Center Director

A Claude plugin for the director of Frontline, Attorney Assistant's answering service for law firms. Built by Advocate Cloud Solutions, 11/30/2026.

## What it does

| Skill | Ask things like |
|---|---|
| Dashboard guide | "What does occupancy mean?", "Why is this red?", "Which dashboard shows abandons by line?" |
| Floor check | "How's the floor?", "Who's been on Away too long?", "How did yesterday go?", "Is the data fresh?" |
| Director advice | "Service level dropped this week, what should I do?", "Should I cut a shift?", "How do I coach on ACE?", "A firm says we missed calls" |
| Weekly brief | "Write my weekly brief", "Summarize the week for leadership", "Draft the update for this firm" |
| Proactive prep (new in 0.2.0) | "Set up my daily prep", "Prep me for tomorrow", "Keep my weekly brief updated" |
| Meeting prep (new in 0.3.0) | "Prep my Pulse Check", "L10 brief", "Leads meeting prep" |
| Call review (new in 0.4.0; call lists and pages in 0.6.0) | "Review call abc12345", "What went wrong on this call?", "Coach her on this call" |
| Fix plan (new in 0.2.0) | "Make a plan to fix the call center", "What should we fix first?" |

## What it needs

Two connectors in her Claude account, named exactly:

| Connector | Gives |
|---|---|
| Frontline Live | The RingCX floor right now, every 2 seconds |
| Frontline Director | Hourly and nightly Frontline figures, ACE scores, outcomes, firm rules and the staffing plan, one call's transcript on request (`call_transcript`) and calls in a window by agent or client (`find_calls`), both used by call-review |

Set both to Always allow for their read-only tools. The plugin holds no keys or connector URLs; it uses her connectors.

## Project knowledge

The plugin keeps no staff names or goals. Put these in the project knowledge: meeting notes she wants kept, a "Frontline people list" (tech, test and AI logins, QA, leads), the current goals including the credits goal, and her answers to the open decisions in the fix-plan skill.

## Artifacts

The pinned Artifact index lists every Frontline page. `skills/dashboard-guide/references/artifacts.md` carries the same list for the skills. Links open only for people Jason Adams has shared them with.

## Changes in 0.6.0

Call-review lists calls by agent, client firm or both (`find_calls` now takes a client), and builds two pages automatically on first use in a conversation: a call list and a single-call review, light mode, ACS look, no caller details (`skills/call-review/references/artifacts.md`). Needs the frontline-data by-client update to be live; until then, listing works by agent only.

## Changes in 0.5.0

Call-review can now find the call itself: it asks the Frontline Director connector's `find_calls` tool for an agent's calls in a time window. Needs the frontline-data `find_calls` update to be live; until then it asks her for the segment id.

## Changes in 0.4.0

New call-review skill: reads one call's transcript through the Frontline Director connector's `call_transcript` tool (fetched on demand, never stored) and gives coaching findings by line number. Requires the Frontline Director connector update (frontline-data) to be live; until then the skill reports the tool is missing.

## Changes in 0.3.0

New meeting-prep skill; her recurring meetings in proactive-prep; open decisions in fix-plan; known alert and data gaps in the dashboard guide; staff names removed from the plugin.

## Changes in 0.2.0

New fix-plan and proactive-prep skills; RingCX Agent Console link; Artifact index and page list; Frontline Flags and ACE situations added to the references; the people list moved to `skills/floor-check/references/people.md`.

## Limits

- Reads only. It never changes RingCX, ACE, Turnkey or the dashboards, and never sends a message for her.
- Call transcripts are read only through call-review, one call at a time; they are never saved or quoted, and caller details are never repeated.
- It does not know attendance records, schedules people asked for, languages, tenure or pay.
- ACE scores are a coaching lead, not a ranking.
