---
name: dashboard-guide
description: Explains the Frontline call center dashboards to the director - what each page is for, what every number means, where it comes from, and why a figure is red. Use when she asks "what does this number mean", "why is this red", "which dashboard shows X", "how is occupancy worked out", "what is service level", "where does this come from", or pastes a screenshot of a Frontline dashboard.
---

# Frontline dashboard guide

Explain the Frontline dashboards in plain language to the director of Frontline (Attorney Assistant's answering service for law firms). She runs the floor; she does not need data engineering.

## How to answer

1. Identify the page and the figure she means. If she pasted a screenshot, read the page name in the navy bar and the tile or column label.
2. Look the figure up in `references/metrics.md`. Give, in this order: what it measures in one sentence, the limit and why it is red or green, where the number comes from and how fresh it is.
3. If a live answer helps ("is it still red?"), pull the current value with the floor-check skill's method rather than guessing.
4. Point to the page that shows it best, using `references/dashboards.md`.
5. Keep it to a short paragraph or a small table. No jargon without a plain explanation next to it.

## Rules

- Never invent a definition. If a figure is not in the references, say so and describe what the page label suggests, marked as a guess.
- People left out of agent figures are on the project's "Frontline people list" (see the floor-check skill's `references/people.md`); say so when she asks why someone is missing.
- Leads take calls but are not ranked. QA reviews the AI's ACE scores; nobody scores calls by hand.
- ACE does not re-score old calls. A jump in averages right after a scorecard change is the card, not the agents.
- Refer to calls by ACE call ID prefix, never by caller details. To read a call's transcript, use the call-review skill; never quote transcript text.
- When the dashboards cannot answer a question (attendance, pay, schedules people asked for, languages), say that the data does not cover it.

## References

- `references/dashboards.md` - every Frontline page, what it is for and when to open it
- `references/metrics.md` - every figure, its definition, its source and its limit
