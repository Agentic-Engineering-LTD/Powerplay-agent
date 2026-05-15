---
name: reply-classification
description: >
  Use when classifying an inbound message in LMiles' inbox that matches
  a pilot send. Use to apply the standard taxonomy, decide on the
  follow-up action, and decide whether to escalate to the CEO. Don't
  use for messages that haven't been matched to a pilot send — those are
  irrelevant inbox noise.
metadata:
  paperclipSkillKey: powerplay/skills/reply-classification
---

# Reply Classification

The taxonomy and decision rules for classifying inbound replies to
pilot outreach. Owned by the Chief of Staff.

## Why classification matters

LMiles is busy. He doesn't want to see autoresponders, OOO notifications,
or polite declines in his digest's "things to look at" section. He DOES
want to see positive leads, meeting requests, and "wrong person, try X"
redirects immediately.

Bad classification means missed leads. Worse, mis-classifying a polite
decline as a positive lead wastes LMiles' time. Worst, mis-classifying an
unsubscribe as a polite decline means Powerplay keeps emailing someone
who legally requested removal.

## The taxonomy

Nine classes. Pick one. If you genuinely can't decide, use `other` and
escalate.

### 1. `positive_lead`

**Signals:**
- Asks for more information ("send me the deck", "tell me more").
- Expresses interest without committing ("looks relevant to our range
  refresh").
- Asks a clarifying question that implies engagement ("which brands
  cover swimwear?").
- Forwards / refers internally ("looping in our category director").

**Action:** Update Outreach row. Open CEO issue with priority=high.
Copy the reply text into the issue description (preserve exact words —
LMiles may want to quote).

### 2. `meeting_request`

**Signals:**
- Explicit booking request ("happy to meet — try these slots").
- Calendar tool link in reply.
- "Let's set up a call" or country-language equivalents.

**Action:** Update Outreach row. Open CEO issue with priority=high.
Note: an AI agent does NOT book the meeting. Human (LMiles or Dan)
handles the calendar invite.

### 3. `polite_decline`

**Signals:**
- "Not at this time" / "not a fit" / "not in scope".
- "We have an existing supplier".
- "Please remove from your list" — see CAREFUL note below.
- "Thanks but no thanks".
- A respectful refusal without GDPR-style language.

**Action:** Update Outreach row. Cancel any pending touches (Touch 2, 3
move to `cancelled` state). No follow-up by the agent system. The CEO
may schedule a 6-month re-touch in v2 if pilot succeeds.

**CAREFUL**: "Please remove from your list" or "stop emailing me" may
read as polite-decline phrasing but legally functions as a GDPR/PECR
unsubscribe. Default to classifying as `unsubscribe` in any ambiguity
— the cost of over-respecting is zero; the cost of under-respecting is
regulatory.

### 4. `not_the_right_person`

**Signals:**
- "I no longer handle apparel — try X".
- "This isn't my remit — please contact Y".
- "Have you spoken to X in our team?"
- Forwarded to someone with no explicit endorsement.

**Action:** Update Outreach row with the redirect info (name + email if
provided). Open a Buyer Finder issue to research the new target. Note
the original buyer's row as `redirected` and don't follow up there.

### 5. `out_of_office`

**Signals:**
- Subject prefix "Automatic reply:" or "Out of Office".
- Body opens with "I am out of the office until [date]".
- Body cites a return date.
- The `Auto-Submitted` header is present (RFC 3834).

**Action:** Note return date in Outreach row's `ooo_until` field.
Schedule Touch 2 retry for return_date + 2 days. No CEO escalation.

### 6. `autoresponder`

**Signals:**
- Subject "Acknowledgement of your message" or similar.
- Body is a generic "we have received your email" template.
- `Auto-Submitted: auto-generated` header.
- Often from `noreply@` or shared inboxes.

**Action:** Note in row's `autoresponder_received` flag. No follow-up
needed. Ignore.

### 7. `unsubscribe` / `gdpr_request`

**Signals:**
- "Please remove me from your mailing list".
- "I do not consent to marketing emails".
- Any reference to GDPR, PECR, "data protection", "right to object".
- "Unsubscribe" as a single word reply.
- Reference to a Data Protection Officer.

**Action:** **Immediately**:
1. Update Outreach row to `do_not_contact = true`.
2. Cancel all pending touches to this buyer.
3. Cancel all pending touches to other buyers on the same retailer
   if the request appears to extend beyond the individual (e.g.
   "remove us" plural).
4. Open a CEO issue with priority=critical. The CEO records the
   request in the GDPR log (a sheet in the workbook OR a separate
   doc — confirmed at Strategy Day).
5. Note the timestamp — under GDPR, opt-outs must be honoured within
   30 days, in practice within a few.

The legal basis for the original send was legitimate interest;
this is the explicit withdrawal of that interest. Honour it.

### 8. `spam_complaint`

**Signals:**
- "You are sending unsolicited mail".
- "I am reporting this to my IT department".
- Forwarded message from "Postmaster" or "Mimecast Alert".
- Cc to a `compliance@` or `legal@` address.
- Tone shifts from polite to formal-cease.

**Action:**
1. Treat as `unsubscribe` (above) immediately — same row updates,
   same cancellations.
2. Open CEO issue with priority=critical, labelled `deliverability-risk`.
3. **Stop all activity to that domain** — not just that buyer. Set
   `_AgentState!domain_blacklist` to include the recipient domain.
4. The CEO investigates whether other buyers on the same domain need
   similar treatment.

A spam complaint is a sender-reputation event. Multiple complaints
from the same domain or industry could affect LMiles' deliverability
to all of EU retail.

### 9. `other`

Anything that doesn't fit cleanly. Use this when in genuine doubt.

**Action:** Open a CEO issue with priority=medium. Copy the reply text.
Suggest a tentative classification. Don't update the Outreach row's
`reply_class` until the CEO confirms.

Better to over-escalate `other` than to mis-classify under pressure.

## Mimecast considerations

Replies pass through Mimecast inbound filtering before reaching LMiles'
Inbox. Some implications:

- **Mimecast quarantine releases** sometimes arrive hours after the
  original receipt timestamp. The `receivedDateTime` may not match the
  buyer's actual reply time. Use the `Date:` header from
  `internetMessageHeaders` for the true reply timestamp.
- **Mimecast may strip attachments** from inbound replies (e.g. signature
  images, calendar invites). The reply body is preserved but the
  attachments may be lost. Don't rely on attachment presence/absence as
  a classification signal.
- **Mimecast adds X-headers** to processed messages (`X-Mimecast-*`).
  Useful for confirming the message passed through corporate filtering
  (vs an external-direct delivery, which shouldn't happen if MX is
  configured correctly).
- **Mimecast quarantine digest emails** to LMiles list messages held
  for review. If a digest mentions a sender from one of our target
  domains, surface to the CEO — it may indicate a reply we're not
  seeing in the Inbox.

## Per-class action summary table

| Class | Outreach row update | Cancel future touches | CEO issue | Priority |
|---|---|---|---|---|
| `positive_lead` | `reply_class=positive_lead, reply_summary` | No (pause for human take-over) | Yes | high |
| `meeting_request` | `reply_class=meeting_request` | Yes (human handles) | Yes | high |
| `polite_decline` | `reply_class=polite_decline` | Yes | No | — |
| `not_the_right_person` | `reply_class=redirected` + new target info | Yes for old, Buyer Finder issue for new | No | — |
| `out_of_office` | `ooo_until=date` | No (delay Touch 2) | No | — |
| `autoresponder` | `autoresponder_received=true` | No | No | — |
| `unsubscribe` / `gdpr_request` | `do_not_contact=true` + retain reason | Yes (all) | Yes | critical |
| `spam_complaint` | `do_not_contact=true` + domain blacklist | Yes (domain-wide) | Yes | critical |
| `other` | unchanged | unchanged | Yes | medium |

## How to classify — the decision flow

Pseudocode:

```
def classify(reply):
    if has_unsubscribe_or_gdpr_language(reply): return "unsubscribe"
    if has_spam_complaint_language(reply): return "spam_complaint"
    if is_autoresponder(reply): return "autoresponder"
    if is_out_of_office(reply): return "out_of_office"
    if redirects_to_someone_else(reply): return "not_the_right_person"
    if asks_for_meeting(reply): return "meeting_request"
    if expresses_interest_or_engagement(reply): return "positive_lead"
    if declines_politely(reply): return "polite_decline"
    return "other"
```

Order matters. `unsubscribe` first because it's the highest-stakes class.
`other` last because it's the catch-all for escalation.

## Quoting in the digest

Per the weekly-digest skill:

- **Positive leads**: quote with attribution. The CEO and LMiles want
  to see exactly what the buyer said.
- **Other classes**: aggregate. "Three polite declines this week, two
  citing existing supplier arrangements" rather than naming and
  quoting each.

## Anti-patterns

- **Classifying "Yes happy to chat" as `polite_decline`** because the
  full reply was short. Read the full message.
- **Classifying "Please remove me" as `polite_decline`**. It's an
  unsubscribe. Even in polite phrasing.
- **Treating an OOO as a positive lead** because it mentioned the
  product. The first reply when they're back is the real signal.
- **Classifying internal forwards as `positive_lead` without seeing
  the forward's body**. Sometimes the forwarder writes "this isn't
  for us, can you handle?" — that's a decline.
- **Auto-escalating every reply**. Over-escalation buries the real signals.
  Only escalate per the table above.
