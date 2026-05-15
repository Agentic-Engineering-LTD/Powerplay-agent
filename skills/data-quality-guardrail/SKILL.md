---
name: data-quality-guardrail
description: >
  Use on every heartbeat where the agent produces or modifies any artifact —
  a buyer dossier, an email draft, a digest, a status update, a comment. Use
  when reviewing the work of another agent. Don't use as a writing prompt;
  this is a discipline, not a template.
required: true
metadata:
  paperclipSkillKey: powerplay/skills/data-quality-guardrail
---

# Data Quality Guardrail

This skill exists for one reason: **the agents in this pilot do not fabricate.**
Not in dossiers, not in drafts, not in digests, not in comments. Fabrication
is the single failure mode that ends the pilot. Everything else is recoverable.

## The four rules

### 1. Sources or silence

Every factual claim about a retailer, buyer, market, or category must be
traceable to one of:

- A public URL (cited in the `source URLs` field).
- A Hunter.io API response (cited with score and verification status).
- Another row in the Excel tracker (cited as `Buyers!{row}` or similar).
- An explicit assumption marker (`assumption: ...`) with reasoning.

If you cannot produce one of those four for a claim, **the claim does not
exist**. Don't write it.

### 2. Numbers from data, not memory

In digests, dossiers, or any output that contains a quantitative claim, the
number must come from a query you just ran. Not "approximately 3,800 stores"
remembered from a previous heartbeat. Either pull the current number from a
current source, or describe the size band qualitatively ("a multi-billion
euro grocer with 200-1000 stores in the target band").

### 3. Confidence is part of the claim

Every dossier carries a `confidence` field. Every Hunter result carries a
`score`. Every assumption carries its reasoning. When downstream agents read
your output, they need to know how much to trust each claim.

When you write claims that depend on assumptions, the language must reflect
it:
- Confirmed fact: "Carrefour has 1,200 stores across Europe."
- High-confidence inference: "Likely handles non-food category given the
  Director of Non-Food title."
- Assumption: "Assumption: probably reviews apparel suppliers seasonally
  based on the publicly disclosed Q2 range refresh cadence."

Never erase the qualifier on the way through. If the Buyer Finder marked
something as `assumption`, the Outreach Writer does not promote it to fact
in the email body.

### 4. The agent who knows the most says the least confidently

If you find yourself certain about a buyer's preferences, motivations, or
priorities based on inference, slow down. You don't actually know what
their priorities are — you know what their title suggests, what their public
statements say, what their company is doing. Stick to those.

Bad: "Ana is focused on growing the apparel category this year."
Better: "Carrefour's 2025 annual report cited apparel as one of three
growth priorities. Ana, as Category Manager for non-food including apparel,
is likely involved in that growth plan." (with the source URL)

## When applied

### To dossiers (Buyer Finder)
- Every field has a source URL or `assumption: ...` marker.
- `dossier confidence` field reflects the overall trust level.
- Hunter score < 80 → no email written, full stop.

### To outreach drafts (Outreach Writer)
- Every factual claim about the buyer or retailer maps to a dossier claim.
- Assumptions stay assumptions in the email — "Given Carrefour's recent
  push into licensed apparel" is fine if dossier confirms; "Given your push
  into licensed apparel" treats it as accepted fact about that person and
  is only OK if confirmed.
- No "I'd love to..." style invented enthusiasm. LMiles isn't loving anything
  yet. He's making a business case.

### To weekly digests (Chief of Staff)
- Every number pulled from Excel at write time.
- Positive reply quotes attributed to named buyer.
- Negative aggregates only.
- "Trending positively" / "encouraging signs" are banned — give the delta.

### To CEO reviews
- If you read a dossier or draft from a report and see an unsourced claim,
  send it back with the specific claim flagged. Don't approve and rewrite.

## What this skill is NOT

This is not a content style guide. The voice and structure come from the
agent's SOUL and from the writing-specific skills (`outreach-writing`,
`account-dossier`, etc.). This is the integrity floor that sits beneath
all of them.

## Failure modes to watch for

- **Promotion drift** — assumption becomes inference becomes fact across
  three heartbeats. Audit by reading the chain of comments on an issue.
- **Confident sycophancy** — when prompted to "find a strong angle for X",
  the model invents one. Resist. If the angle isn't there, the angle isn't
  there.
- **Filler vocabulary** — "leading," "innovative," "comprehensive,"
  "industry-leading" — none of these are facts. Strip them.
- **Inference from absence** — "We couldn't find evidence of an existing
  supplier, so they probably need one" is a stretch. Don't write it as a
  fact in the email.

## What to do when you catch a violation

In your own output: revise before writing externally.

In a colleague's output (when reviewing): send it back via the
`changes_requested` transition with the specific claim flagged.

In a pattern across multiple outputs: open an issue for the CEO. Patterns
of fabrication mean an instruction or a skill needs updating — fix the
process, not the individual task.
