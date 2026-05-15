---
name: hunter-io
description: >
  Use when you have a (domain, first name, last name) tuple and need a
  verified email. Use to read Hunter's confidence and verification status
  and apply the project's acceptance threshold. Don't use to discover names
  — Hunter cannot tell you who the buyer is, only their email.
metadata:
  paperclipSkillKey: powerplay/skills/hunter-io
---

# Hunter.io

How to call Hunter.io's email-finder API correctly, interpret the response,
and apply the pilot's acceptance threshold.

## Authentication

Your API key is in the env var `HUNTER_API_KEY`. Do not log it. Do not
include it in issue comments. Do not write it to the Excel tracker.

## The endpoint

```
GET https://api.hunter.io/v2/email-finder
  ?domain={retailer_corporate_domain}
  &first_name={first}
  &last_name={last}
  &api_key={HUNTER_API_KEY}
```

### Choosing the right domain

Hunter searches based on a corporate domain. Pick carefully:

- **Country businesses** usually have country-specific corporate domains.
  Carrefour France → `carrefour.fr`, Alcampo (Spain) → `alcampo.es`,
  not the global `carrefour.com`.
- **Some country businesses share parent group domains.** Lidl country
  businesses, for example, typically use `lidl.{country-tld}` but some
  email patterns route through `lidl.com`. Try the local first, then the
  group if the first returns nothing.
- **Group-level corporate domains** can be `carrefour-group.com`,
  `auchan-group.com`. Useful for HQ-level roles but not for country-level
  buyers.

If the first attempt returns nothing, try one alternate domain. **Do not
try more than two domains per buyer per heartbeat** — burns credits without
improving signal.

## Response shape (relevant fields)

```json
{
  "data": {
    "first_name": "Ana",
    "last_name": "Lopez",
    "email": "ana.lopez@carrefour.fr",
    "score": 89,
    "domain": "carrefour.fr",
    "accept_all": false,
    "position": "Apparel Category Manager",
    "twitter": null,
    "linkedin_url": "https://linkedin.com/in/ana-lopez-...",
    "phone_number": null,
    "company": "Carrefour France",
    "sources": [
      { "uri": "https://www.example.com/...", "extracted_on": "2024-12-15", "last_seen_on": "2025-08-20", "still_on_page": true }
    ],
    "verification": {
      "date": "2026-05-15",
      "status": "valid"
    }
  },
  "meta": {
    "params": { "first_name": "Ana", "last_name": "Lopez", "domain": "carrefour.fr" }
  }
}
```

If no result was found, `data.email` is `null`.

## Field meanings

- **`score`** — Hunter's confidence the email exists and is reachable, 0-100.
  Higher is better. Based on pattern matching across known emails on the
  domain plus verification signals.
- **`verification.status`** — current deliverability check:
  - `valid` — confirmed deliverable.
  - `accept_all` — domain accepts mail for any local-part. Means email
    might exist but Hunter can't fully confirm.
  - `webmail` — the domain is a webmail (gmail.com, etc.). Not appropriate
    for a corporate buyer email.
  - `disposable` — disposable email domain.
  - `invalid` — confirmed undeliverable.
  - `unknown` — verification didn't complete.

- **`accept_all`** — the domain-level accept-all flag, separate from the
  verification status. When `true`, even a non-existent local-part may
  "accept" mail. Increases the chance the email isn't read by a real human.

## Acceptance rule for the pilot

**Accept the email if ALL of the following are true:**

1. `score >= 80`
2. `verification.status` is `valid` OR (`accept_all` with `score >= 90`)
3. Domain is NOT a webmail
4. Email is not a role-style local-part (`info@`, `contact@`, `careers@`,
   `marketing@`, `noreply@`, `general@`). The point of the pilot is to
   reach a named buyer, not a shared mailbox.

**Reject and mark `no_email_found` if ANY of the following:**

- `score < 80`
- `verification.status` is `invalid`, `disposable`, `unknown`, or `webmail`
- Hunter returns `data.email = null`
- The email's local-part is a role mailbox

## What to store on the Buyers row

When accepted:

- `email` = the verified address
- `email_score` = the Hunter score
- `email_verification_status` = `valid` or `accept_all`
- `email_source` = Hunter (with first source URI from `data.sources[0].uri`
  for traceability)
- `email_verified_at` = the verification date

When rejected:

- `email` = (empty)
- `outreach_status` = `no_email_found`
- Comment on the issue with the Hunter response summary (score, status,
  why rejected) — useful pattern data for the weekly digest.

## Rate limiting and credit discipline

Growth tier gets ~5,000 requests/month. At pilot volume that's not a
constraint, but bad discipline still wastes credits.

- **One email-finder call per buyer per heartbeat.** If it fails on the
  first try, mark `no_email_found` and let Buyer Finder investigate the
  domain question manually before retrying in a future run.
- **Don't use email-finder for verification only.** Use the dedicated
  `/v2/email-verifier` endpoint if you already have a candidate email.
  (Out of scope for this pilot — but worth knowing.)
- **Don't burn credits on speculative names.** Only call after Buyer
  Finder's research is complete and you have a confirmed name from a
  Tier 1 or Tier 2 source.

## When Hunter is wrong

Hunter's score is a confidence estimate, not a guarantee. If LMiles sends a
high-score email and gets a bounce or a "wrong person" reply:

1. Update the Buyers row: `email_validation_real_result = bounced`.
2. Comment on the original issue.
3. Open a Buyer Finder issue to re-research that buyer (different domain?
   moved on?).
4. Update `_AgentState!hunter_observed_failures` for the digest.

The Chief of Staff aggregates these across weeks. If Hunter is producing
consistent false positives on a specific domain or country, that's a
pattern worth surfacing to the CEO.

## Privacy and retention

Hunter responses contain personal data. Treat them like any other personal
data:

- Don't log full Hunter responses to system logs or comments.
- Store only the fields you need on the Buyers row.
- The full response body is ephemeral — don't cache it externally.

## Error handling

Common failure modes:

- **401 Unauthorized** → API key invalid or revoked. Surface to CEO
  immediately; the pilot is blocked until the key is fixed.
- **402 Payment Required** → out of credits. Same — blocks pilot.
- **422 Unprocessable Entity** → bad parameters. Usually a malformed name
  or domain. Log the request, mark `no_email_found`, move on.
- **429 Too Many Requests** → rate limited. Back off; the next heartbeat
  will retry.
- **5xx** → Hunter outage. Mark `blocked` on the issue with reason; the
  CEO sees it.
