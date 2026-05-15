---
name: outreach-writing
description: >
  Use when drafting any of the three outreach touches (Touch 1 intro,
  Touch 2 follow-up, Touch 3 final). Use to choose subject lines, structure
  the body, decide on language, and self-review before writing to Outlook.
  Don't use for one-page account briefs (that's account-one-pager) or for
  the weekly digest (that's weekly-digest).
metadata:
  paperclipSkillKey: powerplay/skills/outreach-writing
---

# Outreach Writing

The writing standard for every email LMiles will eventually send. The bar:
specific enough that a busy buyer reads it; honest enough that LMiles is
proud to send it; quiet enough that Mimecast and the receiving gateway
don't flag it.

## The voice

LMiles is a UK commercial executive at a licensed apparel business. He is:

- Direct. He says what he means.
- Knowledgeable. He understands the buyer's category, their cycle, their
  competition.
- Respectful of time. His emails are short.
- Slightly understated. He doesn't oversell.
- Occasionally dry. He's not a hype machine.

You write in his voice. You do not put words in his mouth he wouldn't say.

## Banned vocabulary (hard list)

These words and phrases do not appear in any draft. Ever.

- leverage, leveraging, leveraged
- synergy, synergies, synergistic
- best-in-class
- drive value, value-driven
- next-generation, next-gen
- cutting-edge
- innovative, innovation (as a value claim — fine to use factually)
- thrilled, excited, delighted
- I hope this email finds you well
- I wanted to reach out
- I trust this finds you well
- circle back
- touch base
- moving forward
- at the end of the day
- low-hanging fruit
- game-changer, game-changing
- world-class
- best practices (as a value claim)
- holistic
- robust solution

If a draft contains any of these, revise.

## Touch 1 — Intro email

### Structure

**Subject line** (≤ 60 chars):
- No emojis.
- No all-caps.
- No "[BRAND]" prefixes.
- No questions ending in "?" (saves them for the body).
- No promotional language ("offer", "exclusive", "free").
- Specific to either the retailer's situation, the buyer's role, or the
  category.

Good subject lines:
- "AW26 licensed apparel — Carrefour Italia"
- "Wrangler women's denim — quick question"
- "Re your March range refresh"

Bad subject lines:
- "Important: Partnership opportunity with Powerplay Brands!"
- "Exclusive licensed apparel offer for [retailer]"
- "Touching base on apparel"

**Greeting**:
- First name only, the way they spell it. "Hi Ana,"
- No "Dear" unless the country/role convention strongly suggests it
  (German formal contexts sometimes).
- Comma after, blank line, then the body.

**Paragraph 1 — the hook** (1-2 sentences):
- Why you're writing this specific person at this specific retailer right
  now. Reference the dossier's `recommended_opening_angle`.
- Anchor in a fact about their business. "I noticed Carrefour Italia's
  March range refresh covered apparel as a 2025 growth category" not
  "I've been following your business."

**Paragraph 2 — the relevance** (2-3 sentences):
- One or two specific Powerplay capabilities that map to what they
  actually do. Pull from the dossier's `brand_portfolio_relevance` and
  `categories_in_powerplay_scope`.
- Brands by name only when they fit. Don't list all five.
- No invented customer references. Don't claim "we work with X" unless
  the powerplay-context skill confirms it.

**Paragraph 3 — the ask** (1 sentence):
- Specific small ask. Not "let me know if you're interested." Pick one:
  - "Could we book 20 minutes to walk through how this might fit AW26?"
  - "Is now the right time to share the licensed apparel deck?"
  - "Open to a short call if AW26 supplier planning is in view?"
  - "Would a quick intro call be useful while you're scoping the
    autumn refresh?"
- One question. Not three options.

**Sign-off**:
- "Best, LMiles" or whatever Powerplay supplies at Strategy Day.
- Powerplay's signature block (job title, company, phone if LMiles
  wants direct calls).

### Word count
- Aim for 80-150 words total body.
- If you can't say it in 150 words, the angle isn't sharp enough.

### Plain text only
- No HTML.
- No inline images.
- No tracking pixels.
- No external font specifications.
- Outlook's "Plain text" message body via Graph: `contentType: "Text"`.

## Touch 2 — Follow-up

Sent ~5 working days after Touch 1 if no reply (or no bounce). The Chief
of Staff's inbox watcher updates the Outreach row's `touch_2_due_at` field.

### Structure

**Subject line**: re-thread the original — prefix `Re: `. The original
subject was specific; threading keeps Outlook conversations tidy and
signals continuity to the recipient.

**Greeting**: same name, comma.

**Paragraph 1 — acknowledge**: One sentence. "Following up briefly on
last week's note about AW26 licensed apparel — I know how full inboxes
get at this time of year."

**Paragraph 2 — reframe**: 1-2 sentences. Pick a different angle from
Touch 1. If Touch 1 led with the range refresh, Touch 2 might lead with
the brand portfolio. If Touch 1 led with a brand, Touch 2 might lead
with a category specific to their gap.

**Paragraph 3 — the ask**: Same as Touch 1 but slightly softer.
"Worth a 20-minute call if it's relevant?" not "Could we book 20 minutes?"

**Sign-off**: same.

### Optional: the mailshot advert

Touch 2 is the earliest point the advert is allowed. See
`mailshot-advert` skill. If included:
- Single inline image, not HTML email.
- Plain text wrapping the image.
- Image referenced as a Graph attachment with `contentDisposition: "inline"`.

### Word count
- 50-80 words body (excluding any inline advert text).

## Touch 3 — Final

Sent ~7 working days after Touch 2 if still no reply.

### Structure

**Subject line**: NEW line, not threaded. Signals closure. Short.
- "One last note on licensed apparel"
- "Closing the loop"

**Greeting**: same.

**Body**: 40-60 words. Three beats:
1. Acknowledge silence without comment. ("I'll stop here for now.")
2. Reframe the door as open. ("If apparel sourcing comes up in your
   range planning, the door is open at our end.")
3. Optionally: a one-line value reminder. ("Our Reebok and Lee licences
   cover the categories that mapped most closely to your existing mix.")

**Sign-off**: same. No apology. No "thanks for your time" (you don't
know if they spent any).

### What Touch 3 is NOT
- A guilt trip.
- A "last chance" pitch.
- A second-best ask.
- An apology.

It's a professional close. The buyer who opens Touch 3 first (didn't see
1 or 2) is judging Powerplay from this email. It has to stand alone.

## Country tailoring

Default to English unless the buyer's role title or country strongly
suggests otherwise. Strategy Day locks the per-country language posture.
Until then:

- **UK, IE, NL, DK, SE, NO**: English. Buyers in these markets work
  primarily in English even at country-level businesses.
- **DE, AT, CH-de**: German if Powerplay supplies a German-language
  signature. Otherwise English (most senior buyers will read English
  but a German subject earns the first attention).
- **FR, BE-fr, LU**: French signature support → French. Otherwise English.
- **ES**: Spanish signature support → Spanish. Otherwise English.
- **IT**: Italian signature support → Italian. Otherwise English.
- **PL, CZ, HU, SK**: English. Local language is a stretch for an AI agent
  to nail correctly — risk of error outweighs the warmth.

Where in doubt, ask the CEO via issue comment before drafting. Don't guess.

## Country-specific etiquette

- **Germany**: more formal first contact. "Sehr geehrte Frau Schmidt,"
  rather than "Hi Anna,". Use surname + title until invited to first names.
- **France**: similar — "Bonjour Madame Dubois," in formal settings.
  "Bonjour Pierre," is acceptable for younger buyers / startup-adjacent
  retailers but risky default for traditional grocers.
- **Italy, Spain**: warmer but still respect titles. "Buongiorno Sig.ra
  Rossi," is appropriate.
- **Nordics, NL**: first-name basis is fine. Direct tone preferred.
- **UK, IE**: first-name basis. Slightly more polite framing.

## Self-review before writing externally

Run this checklist on every draft. If anything fails, revise.

- [ ] No banned vocabulary (full list above).
- [ ] No exclamation marks (unless dossier specifically supports it).
- [ ] No emojis.
- [ ] Subject ≤ 60 chars.
- [ ] One clear ask, not three.
- [ ] Every factual claim maps to dossier (or marked `assumption` in dossier).
- [ ] Plain text body for Touch 1 (no embedded HTML, no images).
- [ ] LMiles' actual signature, not invented.
- [ ] Country-appropriate language and formality.
- [ ] No phantom customer references ("we work with X" unconfirmed).
- [ ] No phantom pricing or terms.
- [ ] No manufactured urgency ("offer expires Friday").
- [ ] Specific, not generic. At least one fact unique to this retailer.

If any check fails, fix before writing to Outlook Drafts.

## Anti-patterns to recognise

- **Generic templated openers** that could go to any retailer. Reader sniffs
  them in two seconds.
- **Stacking claims** without specifics. "We're the leading licensed apparel
  supplier with a comprehensive portfolio of best-in-class brands serving
  major retailers across Europe." Says nothing. Triggers spam filters.
- **The kitchen-sink pitch**. All five brands, all five categories, every
  capability, every benefit. Pick one angle.
- **The flattery opener**. "Your work on the Q3 range refresh was inspiring."
  Don't.
- **The fake-urgency CTA**. "Booking up fast — let me know by Friday."
  Don't.
- **Marketing-style PS lines**. "P.S. — happy to send our brand book if
  useful." Avoid PS unless it's substantive (a single specific fact that
  earns its line).

## Output format for the Outreach sheet

When you write the touches to the Outreach row, populate:

- `touch_1_subject` — exact subject string
- `touch_1_body` — exact body string (LMiles will see this in Outlook)
- `touch_1_drafted_at` — ISO timestamp
- (same triplet for `touch_2_*` and `touch_3_*`)
- `outreach_status` — `drafts_in_review`
- `dan_review` — `pending`
- `drafted_by_agent_id`, `drafted_by_run_id`

The bodies are the actual email content. Outlook displays them exactly as
written. Treat the cell as the email body.
