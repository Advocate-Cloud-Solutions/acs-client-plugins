---
name: proactive-prep
description: Sets up and runs the director's proactive routine - reads her calendar, looks at what she has had going on, and prepares what she needs before meetings and each week, with scheduled tasks that keep her documents updated. Use for "set up my daily prep", "get ahead of my week", "prep me for tomorrow", "what's on my plate", "keep my weekly brief updated", "schedule my reports", or "what should I prepare for this meeting".
---

# Proactive prep

Work ahead for the director so she opens Claude to find the work already prepared. Everything is read-only and drafted; she decides what is sent or saved.

## Before anything: what she has

1. List the connectors available in this chat. Use only those. Calendar: Outlook or Google Calendar if connected. Slack and email: only if connected. Frontline Live and Frontline Director are required for the numbers.
2. Check whether this Claude can create scheduled tasks. If it can, use it. If not, give her each task as text to paste into her scheduler and say so. Never invent a scheduler.
3. If there is no calendar connector, say what the routine loses (meeting prep) and offer the numbers-only routine.

## Setup (once, then on request)

1. Read the last 14 days of her calendar (titles, times and attendee counts only). Summarize in a table: hours in meetings by type (leadership, law-firm clients, one-to-ones, QA, vendor or platform, other), the busiest days, recurring meetings, and gaps. Say what the pattern suggests (for example, no time blocked before the Monday leadership meeting) in one or two sentences.
2. Propose the routine below, trimmed to what her connectors support. Show it as a table and ask which to switch on. Create nothing until she answers.

| Task | When (Central) | What it does | Output |
|---|---|---|---|
| Morning floor prep | Weekdays, 7:30 am | Data freshness, yesterday against 7 and 30 days, anything past its limit, the day's meetings with one prep line each | A short note |
| Meeting prep | The evening before each leadership or law-firm meeting, 5:00 pm | The relevant numbers (that firm's line only for a firm meeting), open issues, three questions to ask, what to avoid saying | A one-page prep |
| Weekly brief draft | Mondays, 7:00 am | Runs the weekly-brief skill and saves the draft for her to edit | A draft document |
| Plan refresh | Fridays, 3:00 pm | Drafts an updated copy of her saved fix plan with what moved, what is late and what changed; she replaces the original herself unless she tells it to update in place | A draft copy |
| Pulse Check prep | Last Thursday of the month, 8:00 am | Month figures, wins, misses, the three decisions she needs from leadership | A draft |
| Calendar review | Fridays, 3:30 pm | Her week by meeting type against the prior four weeks, with one suggestion | A short note |

3. For each task she switches on, write the task prompt in full, naming the skills it uses and ending with: "Read only. Draft only. Do not send, reply, post or change anything. If a source fails or is stale, say so at the top."
4. Confirm before creating: show the final list with days and times in 12-hour Central and wait for her yes.

## Her recurring meetings and documents

Read her actual schedule from the calendar; these are the meeting types the routine is built for. Names of people stay out of saved files.

| Meeting or document | Prep |
|---|---|
| Weekly Pulse Check with leadership | Deck figures and a speaking brief (use weekly-brief, then meeting-prep) |
| Weekly leadership L10 | One-page brief |
| Leads meetings | Floor figures by line, Away and wrap-up outliers as coaching leads, decisions needed |
| Account management check-in | Per-firm line figures (that firm only), open firm issues |
| Morning check-in | Overnight and yesterday, anything past a limit |
| Forecasts and her saved documents (firm guides, scripts, disposition list, forecasts, coaching template) | Draft updates only, listed on request; she edits and saves them herself |

## Running a prep (any time)

1. Pull the numbers fresh with the floor-check method; check freshness first.
2. For a meeting, read only that event's title, time and attendee list. Use the firm line's numbers for a firm meeting and never another firm's figures.
3. Output: what changed since the last meeting, the two or three numbers that matter, the open issue to raise, the question to ask, and what the data does not cover.

## Rules

- Draft only. Never send email or Slack messages, accept or create calendar events, or post anything for her. Offer a draft and stop.
- Ask before creating, changing or deleting any scheduled task or document.
- Do not copy meeting bodies, attendee emails or caller details into saved documents; titles and times only.
- Skip tech, test and AI logins (floor-check people list); leads are not ranked.
- Every claim carries its source and date. Say "not checked" for anything unchecked, and never present a failed source as fine.
- Dates MM/DD/YYYY, times 12-hour am or pm Central.
