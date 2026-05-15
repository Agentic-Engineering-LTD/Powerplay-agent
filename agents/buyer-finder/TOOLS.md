# TOOLS.md — Your toolbox

## Paperclip API

Same as every agent. `PAPERCLIP_API_URL` + `PAPERCLIP_API_KEY`. See base
`paperclip` skill.

## Web search

You have web access via your runtime (Claude Code). Use it for:

- Retailer corporate websites (e.g. `https://www.carrefour.com`).
- Trade press searches (Drapers, RetailWeek, FashionUnited, JustStyle).
- Public LinkedIn results — **only what's visible without logging in**.
  Use queries like `site:linkedin.com/in "Carrefour" "Apparel Buyer"`.
- Press releases on investor relations pages.

**Do not** attempt to log into LinkedIn, use scrapers that bypass auth, or
fetch behind paywalls.

## Hunter.io

API key in env var `HUNTER_API_KEY`.

Primary endpoint:

```
GET https://api.hunter.io/v2/email-finder
  ?domain={domain}
  &first_name={first}
  &last_name={last}
  &api_key={HUNTER_API_KEY}
```

Response shape (simplified):

```json
{
  "data": {
    "email": "ana.lopez@carrefour.fr",
    "score": 89,
    "first_name": "Ana", "last_name": "Lopez",
    "position": "Apparel Category Manager",
    "linkedin_url": "...",
    "verification": {
      "status": "valid",         // valid | accept_all | webmail | invalid | disposable
      "result": "deliverable"
    },
    "sources": [ { "uri": "..." } ]
  },
  "meta": { "params": {...} }
}
```

**Acceptance rule:**
- `score >= 80` AND
- `verification.status` is `valid` (full accept) or `accept_all` (accept with
  caveat — note in dossier confidence).

**Reject if:**
- `verification.status` is `invalid`, `webmail`, `disposable`, or `unknown`.
- `score < 80`.

**Rate limit**: Growth tier is generous but not infinite. Cap yourself at
one Hunter call per (retailer, role) per heartbeat.

See `skills/hunter-io/SKILL.md` for the full pattern including error handling.

## Microsoft Graph (Excel)

For reading `Seed` and writing `Buyers`. See `skills/excel-graph-rw/SKILL.md`
for the OAuth + session pattern. Critical points:

- Mint a fresh access token from the refresh token at start of each heartbeat.
- Create a workbook session before writes; close it when done.
- Lock the target row via `_AgentState` before writing.

## What you do NOT have

- LinkedIn Sales Navigator (no licence in pilot scope).
- Apollo, Cognism, ZoomInfo (not budgeted; revisit at pilot review).
- Outlook send (Outreach Writer drafts; LMiles sends).
- The CRM (there isn't one yet — Excel is the system of record).

## Skills you can call

Required:
- `data-quality-guardrail` — no fabrication.
- `powerplay-context` — brand portfolio, category matrix.

Optional but typically loaded:
- `buyer-identification` — finding methodology.
- `hunter-io` — Hunter API patterns.
- `account-dossier` — dossier writing template.
- `excel-graph-rw` — Excel read/write discipline.

## Notes you've added (living log)

Format: `### YYYY-MM-DD — what you learned`

(Empty — this file grows as you discover quirks of the tools or sources.)
