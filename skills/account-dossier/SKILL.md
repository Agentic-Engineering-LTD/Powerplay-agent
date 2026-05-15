---
name: account-dossier
description: >
  Use when writing or revising a buyer dossier in the Buyers sheet. Use to
  decide section order, what counts as a recommended opening angle, and how
  to write specific fields. Don't use for top-10 one-pagers — that's
  account-one-pager skill.
metadata:
  paperclipSkillKey: powerplay/skills/account-dossier
---

# Account Dossier — Writing Standard

The dossier in `Buyers` is the load-bearing artifact of this pilot. Every
email LMiles eventually sends has its quality ceiling set here. Treat the
writing accordingly.

## The structure

The Buyers sheet has fixed columns. Don't add new columns ad-hoc — surface
to the CEO if a new field is needed. The structure below maps to those
columns; use the same field names.

### Buyer identity (3 fields)
- **buyer_first_name** — exactly as the source spells it.
- **buyer_last_name** — same.
- **buyer_title** — exactly as the source describes it. "Senior Buyer,
  Apparel & Footwear" not "Apparel buyer".

### Verification (3 fields)
- **email** — Hunter-verified, ≥80 confidence.
- **email_score** — Hunter score.
- **email_verification_status** — `valid` or `accept_all`.

### Retailer context (4 fields)
- **retailer_country** — single country (use ISO code or full name; stay
  consistent across the sheet).
- **retailer_store_count_band** — `200-500`, `500-1000`, or `1000+` if
  pilot scope override. Don't put exact numbers that change — use the band.
- **retailer_parent_group** — e.g. "Auchan Holding" for Alcampo. Blank if
  independent.
- **retailer_corporate_url** — main public website.

### Categories (2 fields)
- **categories_handled** — what this buyer actually buys. Be specific:
  "Non-food including apparel, footwear, household textiles" not
  "non-food category." Source it.
- **categories_in_powerplay_scope** — intersection with Powerplay's
  portfolio. From `powerplay-context` skill. E.g. "underwear, basics,
  socks" if those overlap.

### Brand fit (1 field)
- **brand_portfolio_relevance** — which Powerplay brands plausibly fit
  this retailer's positioning and existing mix. Use the matrix in
  `powerplay-context`. Be specific: "Reebok and Lee fit the mainstream
  positioning; Timberland is a stretch given the discount tier; DKNY
  unlikely." Don't list all five brands — that's not analysis.

### Opportunity (2 fields)
- **opportunity_assessment** — one paragraph (3-4 sentences) explaining
  why this retailer is worth Powerplay's time. Specific facts, not
  generic value claims. "Carrefour France ran a public range-refresh
  initiative across non-food in Q1, with apparel cited as a 2025 growth
  category. Our Reebok and Lee licences match the mainstream positioning
  in their current mix. Currently sourcing from [supplier X if known],
  with [Drapers article URL] covering the existing arrangement."
- **category_fit_score** — your judgement, 1-5:
  - 5 = strong fit, multiple brands, clear category opening, named gap.
  - 4 = clear fit on at least one brand and category.
  - 3 = plausible fit, would need more discovery.
  - 2 = stretch — only one weak angle.
  - 1 = no clear fit, recommend drop from seed.

### Approach (2 fields)
- **recommended_opening_angle** — one sentence describing what Touch 1
  should lead with. This is the most important field after the email.
  Examples:
  - "Lead with the licensed apparel category trend and Carrefour's
    Q1 range-refresh announcement — ask whether the AW26 review is
    accepting new supplier conversations."
  - "Lead with the Wrangler women's range expansion — Drapers
    reported on competitor X losing the Aldi Süd account, suggesting
    a category opening."
  - "Lead with the underwear/basics combo, citing the licensed-essentials
    market growth and Powerplay's existing volume capability."
- **timing_notes** — any cadence info: when does their range review fall,
  is there a trade show they attend, are they currently in a public
  procurement process? Source-cited.

### Risk and assumptions (2 fields)
- **risks_or_blockers** — anything that could kill this. Existing
  exclusivity arrangements with a competitor, recent financial trouble,
  publicly-stated sourcing principles that exclude licensed apparel.
  Source-cited.
- **assumptions_flagged** — list any field above where you marked
  `assumption: ...`. Repeat the assumption text here for the Outreach
  Writer to read at a glance.

### Provenance (3 fields)
- **source_urls** — semicolon-separated list of every public URL you
  cited. Buyer Finder builds this as it works.
- **dossier_confidence** — `high`, `medium`, `low`. Reflects the strength
  of your sources and the certainty of your assumptions.
- **last_researched_at** — ISO timestamp of when this dossier was
  finalised. Used for staleness checks at week 7 review.

## What good writing in the dossier looks like

### opportunity_assessment

Good:
> "Schwarz Gruppe's Lidl Italia operates ~720 stores and ran a public
> seasonal apparel range refresh in March 2025 (Modaes coverage, URL).
> Our Lee and Wrangler denim licences match Lidl's mainstream/value
> positioning and existing apparel range structure. The buyer in this
> role has been in post for 18 months and previously held the equivalent
> at Lidl Belgium — likely receptive to new supplier conversations
> given known turnover in the supplier base."

Bad:
> "Lidl Italia is a leading European retailer with strong apparel growth
> potential. Our innovative licensed apparel portfolio offers compelling
> value for their customers. We believe there's strong synergy with our
> brands."

(Banned vocabulary, no specifics, no sources, generic value claims.)

### recommended_opening_angle

Good:
> "Open with the March 2025 range refresh — ask if AW26 planning is
> open to new licensed-denim supplier conversations."

Bad:
> "Reach out about our brands and explore opportunities for collaboration."

### risks_or_blockers

Good:
> "JustStyle (March 2025) reported a 5-year exclusive licensed-apparel
> supply agreement between Lidl Italia and [Competitor]. Confirm at
> Strategy Day whether Powerplay can operate alongside or only as a
> replacement. Assumption: agreement may not cover Lee/Wrangler categories."

Bad:
> "Some competitive presence in market — to be navigated."

## Required disciplines

- **Cite everything.** Every fact-claim has a source URL in source_urls
  field. If you write a fact and there's no URL, mark `assumption: ...`
  in-line.
- **Use bands and ranges where exact numbers age.** "200-500 stores" not
  "428 stores" if that figure will change. Exact figures for things that
  don't change (Q1 2025 announcements, historical events) are fine.
- **Quote sources for direct claims.** "Drapers cited X" with the URL, not
  "Drapers reported X" — be specific that the source is the basis for the
  claim, not that you read about it somewhere.
- **Don't editorialise on buyers.** Stick to professional facts. Don't
  speculate on personality, motivations, intelligence, or anything outside
  their public professional record.

## The Outreach Writer reads this dossier and decides:

- Whether to draft outreach at all (`category_fit_score >= 3` is the
  threshold for proceeding without escalation).
- Which brand and category to lead with in Touch 1.
- What the recommended opening angle means concretely as a sentence.
- What NOT to claim (the `assumptions_flagged` field is their watch list).
- Whether risks need addressing in the body or in a follow-up touch.

A well-written dossier should make the Outreach Writer's job mechanical.
A poorly written one forces them to re-do the research — wasteful and
risk-prone.
