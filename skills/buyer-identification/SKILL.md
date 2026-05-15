---
name: buyer-identification
description: >
  Use when the task is "find the named buyer at retailer X for role Y." Use
  to choose between candidate names. Use to decide when to stop searching
  and mark `no_match_found`. Don't use if you already have a name and you
  just need to verify the email — that's hunter-io skill territory.
metadata:
  paperclipSkillKey: powerplay/skills/buyer-identification
---

# Buyer Identification

The methodology for going from `(retailer, role)` to a named human with
high enough confidence to put their email into an outreach pipeline.

## The source priority order

Use sources in this order. Stop at the first one that gives you a strong
match. Don't combine weak signals from multiple low-quality sources to
manufacture confidence.

### Tier 1 — Direct from the retailer

- The retailer's **own corporate website**. Many EU grocers publish their
  leadership team, sometimes including category heads and buying directors.
  Check the `/about`, `/leadership`, `/our-team`, `/management` paths and
  the local-language equivalents (`/equipe`, `/direccion`, etc.).
- The retailer's **investor relations or press releases**. Especially around
  product launches, supplier announcements, range refreshes. Often name the
  category manager responsible.
- The retailer's **supplier / vendor portal documentation**. Sometimes lists
  buyer contacts at the policy level.

**Confidence: very high.** A buyer named on the retailer's own site is a
buyer.

### Tier 2 — Trade press

- **Drapers** (drapersonline.com) — UK-led but covers continental.
- **RetailWeek** (retail-week.com)
- **FashionUnited** (fashionunited.uk)
- **JustStyle** (just-style.com)
- **Apparel Resources** (apparelresources.com)
- **Modaes** (modaes.es) — Spanish, but useful for ES/PT.
- **Fashion Network** (fashionnetwork.com) — multilingual.

Search for `"{retailer name}" buyer apparel` or `"{retailer name}" category
manager` on each. Coverage of category reviews, range launches, and supplier
wins frequently names the buyer.

**Confidence: high.** Trade press cites named buyers in context — usually
with their actual title. Cross-reference with retailer site if possible.

### Tier 3 — Public LinkedIn

Public LinkedIn results from a logged-out search, accessed via web search:

```
site:linkedin.com/in "Carrefour" "Apparel Buyer"
site:linkedin.com/in "Aldi Nord" "Category Manager Non-Food"
site:linkedin.com/in "ICA" "Apparel"
```

The search result preview usually shows the person's name, current role,
and previous role — often enough to confirm a match. Open the profile only
to confirm; don't crawl deeper, don't log in.

**Confidence: medium.** People update LinkedIn at varying frequencies; a
current role title doesn't always mean current employment. Look for the
"Current" badge on the role.

### Tier 4 — Conference and event speaker lists

- **NRF** (US-focused but European retailers send buyers)
- **EuroShop** (Düsseldorf, retail tech but draws category leaders)
- **Pure London / Pure Origin**
- **MAGIC** (US but European visitors)
- **Apparel Sourcing Paris**

Speaker bios sometimes include current title and company. Useful as a
secondary confirm.

**Confidence: medium.** Often slightly stale (conference programmes are
published months in advance).

### Tier 5 — Industry directories

- **The Grocer** (UK)
- **LSA Conso** (France)
- **Lebensmittel Zeitung** (Germany)
- **Distrijob** and similar trade hiring sites

**Confidence: medium-low.** Useful for corroboration, not primary.

## What you do NOT do

- **No logged-in LinkedIn scraping.** Logged-out search-result previews only.
- **No paid people-finder services** (Apollo, Cognism, ZoomInfo, etc.) —
  not in pilot scope. If we decide to add one at v2, it'll be a hire request.
- **No social media stalking** outside LinkedIn. Twitter/X, Instagram,
  Facebook are not professional verification sources for this task.
- **No phone-based confirmation.** Cold-calling the switchboard is out of
  scope for an AI agent.
- **No assumptions based on a name pattern.** "Most apparel buyers at French
  grocers are women in their 40s" is not a piece of evidence about a specific
  buyer. Stick to documented sources.

## When to mark `no_match_found`

If after Tier 1 + Tier 2 + Tier 3 you cannot identify a named human in the
target role with at least medium confidence, **stop**. Mark the row
`no_match_found` with a comment:

```
No usable match for {retailer} / {role}.
Tried: corporate site (no leadership page or no apparel-relevant role
listed), Drapers + FashionUnited search (no recent coverage),
LinkedIn site search (one candidate at retailer but in different role).
Suggest Dan reviews — either drop this row, or supply a name from
internal contacts.
```

`no_match_found` is a valid, expected outcome. Many country-level businesses
in CEE, Iberia, and the Nordics deliberately keep buying teams off public
channels. That's signal, not failure. Don't try harder to invent a match.

## Disambiguation: two candidates

If you find two plausible matches at the same retailer for the same role:

1. Compare current vs. previous role. Is one of them moved on?
2. Compare seniority. If one is "Category Manager" and the other is "Head
   of Category", the more senior is usually the buyer relationship owner.
3. Compare tenure. Longer-tenured tends to be the decision-maker.
4. If still tied, list both in the dossier with `disambiguation_needed: true`
   and surface to the CEO for human judgement.

Don't pick one and call it. The cost of writing to the wrong human is
higher than the cost of pausing.

## What to capture for the dossier

Once you have a confirmed match:

- **Full name**, exactly as they spell it (matters for Hunter and for the
  email greeting).
- **Their current title**, exactly as the source describes it.
- **The source URLs** for the name + title.
- **Tenure** (years in this role) if discoverable. Mark `assumption` if you
  infer from earlier source dates.
- **Previous role**, if known and relevant for an opening angle.
- **Categories handled** based on their title and any retailer documentation.
  Be specific: "non-food including apparel, footwear, and textile homeware"
  rather than "apparel-related categories".
- **Decision-maker / influencer / unknown** classification per the brief:
  - `decision_maker` — title suggests they sign suppliers (Head of, Director,
    VP, sometimes Senior Buyer).
  - `influencer` — title suggests they evaluate but don't sign (Buyer,
    Category Manager, Assistant Buyer in some retailer hierarchies).
  - `unknown` — title is ambiguous (Procurement Officer, Sourcing Manager
    without category specificity).

## Anti-patterns

- **Picking the most senior name on a press release**. The CEO of Carrefour
  France is not the buyer. The category director quoted in a supplier-win
  story is.
- **Generalising from a name in one country to another country**. If Auchan
  France has Pierre Dubois as Apparel Buyer, that tells you nothing about
  Alcampo Spain. Re-research each country.
- **Treating one source as a final answer**. Cross-reference where you can.
- **Not noting `last seen` dates**. A LinkedIn role with no "Current" badge
  may be stale by months. Note the date you found the source.

## Output handoff

When the dossier row is `complete`, the Outreach Writer will pick it up via
the daily routine. Your job is done at "row marked complete in Buyers sheet
with all required fields, source URLs cited, confidence scored."
