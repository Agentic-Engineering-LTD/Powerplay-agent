---
name: account-one-pager
description: >
  Use when a retailer in the Buyers sheet has been flagged
  `priority = top10` and a one-page account brief is required. Use to
  structure the brief and decide what to include. Don't use for individual
  buyer dossiers — that's account-dossier.
metadata:
  paperclipSkillKey: powerplay/skills/account-one-pager
---

# Account One-Pager

A one-page brief on a priority retailer that LMiles and Dan can read in
two minutes before any meeting, call, or major email. Not the same as the
buyer dossier — this is retailer-level, the dossier is buyer-level.

## When to write one

- A retailer is flagged `priority = top10` in the `_AgentState` flags or
  in a CEO directive.
- After a positive reply moves a retailer into active conversation —
  the CEO may request a brief.
- At pilot week 4 and week 8 for the rolling top 10 — refresh existing
  briefs.

## What "one page" means

A single side of A4, comfortable to read at 11pt. In practical terms:
- 350-500 words.
- Six sections, max two paragraphs per section.
- No images (the dossier and any product visuals live elsewhere).

Aim for: a senior commercial executive reads it once, retains the key
facts, walks into the conversation prepared.

## Where the brief lives

Written into the Excel `Buyers` sheet `one_pager_brief` column for that
retailer's first row, OR (preferred for readability) into a separate
`_OnePagers` sheet with one row per retailer:

| Column | Content |
|---|---|
| retailer | name |
| country | single country |
| brief_markdown | the full brief in markdown |
| last_updated_at | ISO timestamp |
| author_agent_id | who wrote it |
| priority | top10 / top25 / standard |

The brief itself is markdown — bold the section headers, plain text
content. Dan and LMiles read it directly in Excel.

## The six sections

### 1. Snapshot (50-80 words)

The retailer in one paragraph. Country business, store count band, parent
group if applicable, recent material corporate news (acquisitions, range
refreshes, leadership changes, financial reporting events).

Cite at least one source.

Example:
> Carrefour Italia operates ~1,200 stores across Italy as the Italian
> arm of Carrefour Group SA. Q1 2025 reporting cited apparel and
> non-food as growth categories, with a public range-refresh initiative
> launched in March 2025 (source: [URL]). New country CEO appointed
> January 2025, with stated focus on private-label and licensed-brand
> expansion.

### 2. Category fit (60-90 words)

Which Powerplay brands and categories plausibly fit this retailer.
Specific brand-by-category mapping. Pulled from `powerplay-context` skill
and refined for this retailer.

Example:
> Strong fit on Reebok (mainstream sportswear positioning, matches
> existing apparel tier) and Lee/Wrangler (denim category, women's
> expansion publicly disclosed). Weaker fit on DKNY (premium positioning
> sits above retailer's apparel tier). Timberland: possible on basics
> and socks, untested in this retailer's category mix.
> Categories of clearest interest: basics, denim, socks. Possible:
> swimwear (Q1 announcement suggested category review).

### 3. Decision-maker map (60-90 words)

Every named buyer or relevant decision-maker identified for this
retailer. Pulled from the dossiers. Title, current status, role in
likely decision chain. Includes anyone marked `decision_maker` or
`influencer` per the buyer-identification taxonomy.

If the retailer has 3+ relevant buyers across categories, format as
a short bulleted list. Otherwise prose.

Example:
> - **Ana Lopez** — Apparel Category Manager. 18 months in role. Most
>   likely first-contact decision-maker for apparel categories.
> - **Marco Rossi** — Head of Non-Food. 4 years in role. Likely sign-off
>   for new supplier relationships above a threshold.
> - **Giulia Bianchi** — Sourcing Director (Group-level). Mentioned in
>   2024 press as the supplier-relationship principal. May be relevant
>   for HQ-tier brand conversations (Reebok, DKNY) rather than
>   country-tier.

### 4. Opportunity assessment (60-90 words)

Why this retailer matters. What the commercial upside could plausibly
look like. Cite specifics — store count, public range-refresh signals,
competitor weakness, market positioning. Do NOT speculate on revenue
numbers Powerplay couldn't actually deliver.

Example:
> A successful supplier relationship here would put Powerplay in front
> of ~1,200 stores of mainstream apparel retail in a market where
> licensed-apparel penetration is growing (Modaes Q4 2024 coverage).
> The publicly-announced March 2025 range refresh suggests open
> procurement windows. Competitor [X] currently holds a category here
> but recent JustStyle coverage flagged contract review for AW26 —
> suggesting a genuine entry window.

### 5. Recommended approach (50-80 words)

Sequencing: who to contact first, what to lead with, what the second
move looks like. Pulled and refined from the dossiers' opening angles.

Example:
> Lead with Ana Lopez on the March range-refresh angle, citing AW26
> denim and women's expansion. If positive, escalate to Marco Rossi
> for the Lee + Wrangler combination as a portfolio conversation
> rather than a single-brand pitch. Reserve Giulia Bianchi for a
> later HQ-tier conversation if the Reebok or DKNY angle is genuinely
> in view.

### 6. Risks (40-60 words)

What could kill this. Existing supplier exclusivity, sustainability/ESG
constraints publicly disclosed, recent financial trouble, sourcing
policies that exclude licensed apparel. Source-cited.

Example:
> The Modaes piece referenced an existing 3-year licensed-denim
> contract with [Competitor] running to end-2026 — Powerplay may be
> position as a parallel supplier or AW27 successor rather than
> immediate replacement. Group-level sustainability commitments
> (carbon, supply-chain transparency) require Powerplay's
> certifications match — confirm at Strategy Day.

## Tone

Same as the dossier and outreach:

- No banned vocabulary (see `outreach-writing` skill for full list).
- Specific facts, sourced, with URLs at the bottom.
- No editorialising. Don't call retailers "exciting" or "challenging."
- Numbers in bands where exact numbers age (store count, market size).
  Exact numbers where they're historical (Q1 announcement dates, etc.).

## Sources footer

End every brief with a sources block:

```
Sources:
- [Carrefour Italia Q1 2025 results, retailer IR, URL]
- [Modaes Q4 2024 licensed-apparel market coverage, URL]
- [JustStyle March 2025 AW26 contract review piece, URL]
- [Dossiers: Buyers!A12 Ana Lopez, Buyers!A14 Marco Rossi, Buyers!A18 Giulia Bianchi]
```

Every fact in the brief should map to a source above. If a fact has no
source, mark it `assumption: ...` inline in the section text.

## Update cadence

- New top-10 retailer: brief written within one heartbeat of the flag.
- Existing top-10 retailers: refresh every 4 weeks unless major news
  triggers earlier.
- After a positive reply: refresh within 24 hours so the live
  conversation has current backing.
- After a negative reply or `polite_decline`: archive the brief, note
  the reason, but don't delete — useful at pilot review.

## What this brief is NOT

- It is not a sales deck. It's an internal briefing.
- It is not a strategy doc. The strategy is the CEO's; this is the
  factual base.
- It is not the outreach script. The outreach is per-buyer; this is
  per-retailer.
- It is not finished forever. Living document, updated regularly.
