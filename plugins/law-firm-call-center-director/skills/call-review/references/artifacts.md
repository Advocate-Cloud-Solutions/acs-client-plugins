# Call-review artifacts

Two pages, built as Claude Artifacts (one self-contained HTML file each, light mode, no external requests except the fonts link). Build them automatically, without being asked: the first time in a conversation that `find_calls` returns rows, build the call list; the first time a call is reviewed, build the review page. Later runs in the same conversation update the same artifact instead of making a new one. If she says she does not want a page, stop building them for the rest of the conversation.

## What may go on a page

Allowed: the full segment id, kept hidden in a `data-segment` attribute and used only by the Copy button (it travels with a shared page; it is not caller information and reading the transcript still needs the connector), agent names, queue or client names, times, lengths, dispositions, line numbers and times of lines, findings in your own words, coaching points, counts.

Never: caller names, phone numbers, addresses, dates of birth, case facts, transcript text or quotes, the full segment id shown as text (show the first 8 characters), a numeric score, or a pass/fail verdict.

## Look (ACS brand, light mode)

```css
:root { --blue:#0057B8; --dark-blue:#003D80; --light-blue:#E8F0FE; --silver:#ADADAD; --light-silver:#F5F5F5;
        --gold:#FFD700; --charcoal:#1A1A1A; --white:#FAFAFA; --ok:#28A745; --warn:#FFC107; --err:#DC3545; }
body { margin:0; background:var(--white); color:var(--charcoal); font:16px Lato, Helvetica, Arial, sans-serif; }
h1,h2,h3 { font-family:Montserrat, Arial, sans-serif; } h1,h2 { color:var(--blue); }
```

Fonts link: `https://fonts.googleapis.com/css2?family=Montserrat:wght@400;600;700&family=Lato:wght@300;400;700&display=swap`

Header bar: ACS Blue band, white Montserrat "Advocate Cloud Solutions" at left, the page title, and "Supercharging Legal Efficiency" in gold at right. No logo image. Cards: white, 1px silver border, small shadow. Table header row ACS Blue with white text; alternating rows light blue and white. Buttons: ACS Blue, white text, 4px radius, dark blue on hover. Gold only for small highlights. Dates MM/DD/YYYY, times 12-hour am/pm Central. Sentence-case headings. No emoji.

## Page 1: call list

Title "Call list". Subhead: filter used (agent and/or client), window (date, start time, hours) and the time it was pulled. Controls: a text filter box and sort by time, length or queue (plain JavaScript on the embedded rows).

One table row per call from `find_calls`: time, agent, client (queue), length (m:ss), result, disposition, a "Transcript" badge (green when `has_transcript`, silver when not), the first 8 characters of the segment id, and a Copy button for the full id. Rows with a transcript get a line under the table: "Ask Claude: review call <first 8 characters> by <agent>". If `truncated`, a notice that only the newest 50 are shown and she should narrow the window or add the agent. If the call list is for a client and no agent was given, add a count per agent above the table.

Footer note: only calls an agent handled are listed.

## Page 2: single-call review

Title "Call review". Header facts: first 8 characters of the id, agent, client (queue), date and time, length, disposition as recorded. Then, in this order:

1. Coaching lead (one sentence), shown in a light blue card.
2. Findings table: number, finding in your own words, lines (for example "L012 at 01:42"), what to coach.
3. Done well (up to 3) and Coach on (up to 3, most important first), two cards side by side.
4. Needs a person: what the transcript cannot show.
5. What was not checked (for example the ending when the transcript was truncated).

Footer: "Coaching read from the transcript, not a score. QA decides pass or fail." and the pull time. No quotes anywhere.
