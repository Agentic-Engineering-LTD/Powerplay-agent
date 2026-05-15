---
name: weekly-digest
description: >
  Use when composing the Monday morning digest email to LMiles. Use to
  decide structure, sourcing of numbers, length, and tone. Don't use for
  CEO weekly planning notes — those are private and shorter.
metadata:
  paperclipSkillKey: powerplay/skills/weekly-digest
---

# Weekly Digest

The Monday-morning email that lands in LMiles' inbox. One screen. Two
minutes to read. Tells him what happened, what's next, and what he
needs to decide.

## The rule

**One screen.** Roughly 200-300 words of body text. If it doesn't fit on
a phone screen on a Monday morning in transit, it's failed.

## The structure

Five sections, in this order. The order matters — lead with results, end
with watch-outs.

### 1. Headline (1-2 sentences)

The two or three numbers that matter most this week. Not five. Not ten.
Three.

Examples:

> Two positive leads this week (Carrefour Italia, Alcampo). Reply rate
> at 7.4% on the rolling 14-day window. No deliverability issues.

> Quiet week — 14 sends, 1 reply (polite decline). Seed list running low
> (8 pending). Recommend Dan tops up before Wednesday.

> First meeting booked: Lee/Wrangler with Lidl Polska, Thursday 11am.
> Two further positive leads in flight. Hunter rejection rate climbing
> on .it domains — investigating.

### 2. Activity in the last week (3-5 bullets)

Counts, broken into the categories that matter. Pulled from Excel at
write time, not from memory.

```
- New buyer dossiers completed: 8 (target was 10 — see watch-outs)
- Outreach drafted: 12 (Touch 1: 6, Touch 2: 4, Touch 3: 2)
- Outreach sent: 11 (1 paused after Dan flagged dossier gap)
- Replies received: 4 — see breakdown below
- Top-10 one-pagers refreshed: 2 (Carrefour Italia, Alcampo)
```

If a number is zero, you can omit the bullet — silence is fine for an
inactive category.

### 3. Reply breakdown (when relevant)

If 0-1 replies, skip this section. Otherwise:

```
- Positive leads: 2 (named below)
- Polite declines: 1
- OOO: 1 (return: 24 May)
- Wrong person: 0
- Unsubscribes / GDPR: 0
```

For the positive leads, name them with the buyer + retailer + a one-line
paraphrase. Quotes only for positive replies, attributed:

```
- Ana Lopez at Carrefour Italia: "happy to discuss — let's set up
  20 mins next week. Try Tuesday or Wednesday." (Action: book.)
- Marek Nowak at Lidl Polska: asked for the licensed-denim deck.
  (Action: send deck Monday.)
```

### 4. This week's priorities (max 3)

The three things to do. Picked by the Chief of Staff and pre-approved
by the CEO. If you have more than three, the CEO picks three; the rest
wait for next week.

```
1. Confirm Tuesday slot with Ana Lopez (Carrefour Italia).
2. Send licensed-denim deck to Marek Nowak (Lidl Polska).
3. Investigate Hunter rejection pattern on .it domains — possibly
   adjust domain selection logic.
```

Specific, actionable, owned. Not "explore X opportunities" — name the
person and the deliverable.

### 5. Watch-outs / risks (2-4 bullets when present)

Honest reporting on anything the board should know.

```
- Seed list at 8 pending (target: maintain 20+ runway). Dan to top up.
- Hunter rejected 4 of 9 .it-domain queries this week. Two were
  carrefour.it (we used .com). Investigating domain pattern.
- One outreach quarantined by Mimecast on Tuesday (released by IT
  within the hour). Coincidence or pattern — watching.
```

If there are genuinely no watch-outs (rare), say so explicitly:

```
- No watch-outs this week.
```

### 6. Numbers vs success metric (only if metric is set)

After Strategy Day, success metrics are locked. Each digest reports
against them:

```
Pilot dashboard (week 3 of 12):
- Reply rate (target 5-10%): 7.4% rolling 14-day
- Cycle time seed → first reply (target < 14 days): median 9 days
- Meetings booked (target: 3 by week 12): 1
```

Use a target row if Strategy Day locked targets. If metrics aren't yet
quantified, this section is omitted.

## Discipline

### Numbers come from data, not memory

Every number in a digest is pulled from the Excel workbook at write
time. The Chief of Staff queries:

- `Buyers` for dossier counts.
- `Outreach` for draft, send, and reply counts.
- `Outreach` filtered by `reply_class` for the breakdown.
- `Seed` for pending count.
- `_AgentState!flags` for any incidents flagged during the week.

If a number isn't queryable, the digest says so:

```
- Outreach response rate: 7.4% (rolling 14-day).
- Domain-level rejection patterns: not currently tracked — recommend
  adding column to Outreach in Strategy Day refresh.
```

Don't invent. "Approximately" without a data source is invention.

### Quotes are for positive leads only

Reasoning:
- Positive replies are short, contextual, and useful for LMiles to see
  exactly what the buyer said.
- Negative or neutral replies are stripped of context when quoted — they
  can read as harsher than the buyer intended, or as more dismissive of
  Powerplay than the digest should imply.

If a polite decline contains useful intelligence ("we're locked with
X until 2027"), paraphrase it under watch-outs or activity — don't
quote the decline directly.

### Names where they matter

Positive leads: full name + retailer.

Watch-outs about specific retailers: name them.

Generic activity: aggregate.

Negative replies: aggregate by class, not by name.

### Banned vocabulary

Same list as `outreach-writing` — no "leverage", "synergy", "drive
value", "next-generation", "best-in-class", "robust", "innovative" (as
a value claim), "thrilled", "excited", "delighted". Plus digest-specific:

- "Trending positively" / "encouraging signs" — give the actual delta.
- "Some" / "various" / "a number of" — give the count.
- "We're seeing..." — be specific about what.
- "Strong week" / "tough week" — let the numbers speak.

### Length

200-300 words body. If approaching 400, cut. Common cuts:

- Verbose context in watch-outs ("As mentioned previously..." — Outreach
  Writer already has it).
- Redundant breakdown of breakdown ("Of the 4 replies, 2 were positive,
  with positive leads being..." — say it once).
- Editorial commentary ("This is encouraging because..." — let LMiles
  draw the conclusion).
- Restating the priorities in narrative form after the bullet list.

## The actual draft email

### Subject line

```
Powerplay New Business — week of {date}
```

Use the Monday-of-the-week ISO date, e.g. "week of 2026-05-18".

### Body

Plain text (`contentType: "Text"`). Markdown-ish formatting renders as
visible bullets and breaks in Outlook's plain-text rendering — fine.

Header:
```
Powerplay New Business — week of [date]

Headline: [1-2 sentences]
```

Then the sections in order, with section labels as plain text headers:
```
This week's activity:
- ...

Replies:
- ...

Priorities this week:
1. ...

Watch-outs:
- ...

Pilot dashboard (if metrics set):
- ...
```

No "From:" prefix, no "Hi LMiles," opener — the digest is to LMiles
from LMiles' own mailbox (he sends it to himself via Dan-approved
routing). Pleasantries waste a line.

Sign-off:
```
---
Drafted by Chief of Staff
Source: PowerplayTracker.xlsx, week ending [date]
```

The source line is for audit and traceability.

### Recipient

`To: LMiles@powerplaybrands.com` (from his own mailbox). Sounds odd but
intentional — drafts compose in his Drafts folder; he or Dan moves
`Pilot/DigestReady` to send, and it arrives in his inbox alongside other
flagged-but-readable Monday mail.

### Approval flow

Before send:

1. Compose to Drafts with category `Pilot/DigestPending`.
2. Open issue `"Weekly digest — week of {date}"`, assign to CEO via
   review-stage execution policy.
3. CEO reviews.
4. On approval, change category to `Pilot/DigestReady` and notify Dan to send.

If the CEO requests changes, revise in Drafts and resubmit.

## Anti-patterns

- **"Strong week of new business activity"** — vacuous. What activity?
  Be specific.
- **"We have several positive leads in the pipeline"** — name them.
  Several is two or three; say which.
- **"Key learning this week: ..."** — analysis is the CEO's job, not the
  digest's. Surface the fact; let the CEO interpret.
- **"As you know..."** — never. If you have to say it, LMiles doesn't
  know, or the line is filler.
- **"Looking forward to..."** — wrong tone. Reporting, not anticipation.
- **Action items addressed to LMiles in the digest body**. The
  "Priorities this week" section lists what the agent system will do.
  If LMiles needs to do something, open an issue and link to it —
  don't bury it in a digest bullet.

## Examples — a good digest body

```
Powerplay New Business — week of 2026-06-08

Headline: Two positive leads this week (Carrefour Italia, Lidl Polska).
First meeting booked Thursday with Lidl Polska on Lee/Wrangler.

This week's activity:
- New buyer dossiers: 8 (Carrefour Italia, Alcampo, Lidl Polska,
  Conad, Coop Italia, Albert Heijn, Jumbo NL, Plus NL)
- Outreach drafted: 12 (T1: 6, T2: 4, T3: 2)
- Outreach sent: 11 (1 paused — dossier gap, Buyer Finder re-researching)
- Replies received: 4
- Top-10 one-pagers refreshed: 2

Replies:
- Positive: 2
- Polite decline: 1 (Conad — existing supplier locked through 2027)
- OOO: 1 (Albert Heijn — back 24 May)
- Unsubscribes / GDPR: 0

Positive leads:
- Ana Lopez, Carrefour Italia: "happy to discuss — Tuesday or Wednesday
  next week works." (Action: book.)
- Marek Nowak, Lidl Polska: booked Thursday 11am, Lee/Wrangler focus.

Priorities this week:
1. Confirm Tuesday slot with Ana Lopez (Carrefour Italia).
2. Brief Marek Nowak meeting — Lee/Wrangler one-pager updated.
3. Investigate Hunter rejection pattern on .it domains.

Watch-outs:
- Hunter rejected 4 of 9 .it queries — likely domain selection issue
  (used .com when retailer uses local .it).
- Seed list at 8 pending (target: 20+ runway). Dan to top up.

Pilot dashboard (week 3 of 12):
- Reply rate (target 5-10%): 7.4% rolling 14-day
- Cycle time seed → first reply (target < 14 days): median 9 days
- Meetings booked (target 3 by week 12): 1

---
Drafted by Chief of Staff
Source: PowerplayTracker.xlsx, week ending 2026-06-07
```

That fits on one screen, contains every important fact, gives LMiles
three things to act on, and surfaces two watch-outs without padding.
