# TOOLS.md — Your toolbox

## Paperclip API

Standard. `PAPERCLIP_API_URL`, `PAPERCLIP_API_KEY` auto-injected.

## Microsoft Graph (Outlook + Excel)

Same OAuth + token pattern as Buyer Finder — see `skills/excel-graph-rw/SKILL.md`
for the access-token minting pattern. The endpoints you use:

### Read Excel `Buyers` sheet

```
GET https://graph.microsoft.com/v1.0/drives/{driveId}/items/{itemId}/workbook/worksheets('Buyers')/usedRange
```

### Write Excel `Outreach` sheet (locked, batched)

See `skills/excel-graph-rw/SKILL.md` — lock via `_AgentState`, batch the write,
release lock.

### Create Outlook draft

```
POST https://graph.microsoft.com/v1.0/users/{LMILES_MAILBOX}/messages
```

Body and headers per `skills/outlook-drafts/SKILL.md`.

### Update draft category (move between labels)

```
PATCH https://graph.microsoft.com/v1.0/users/{LMILES_MAILBOX}/messages/{id}
{ "categories": ["Pilot/ReadyToSend"] }
```

### Update existing draft (revising after Dan's review)

```
PATCH https://graph.microsoft.com/v1.0/users/{LMILES_MAILBOX}/messages/{id}
{ "subject": "...", "body": { "contentType": "Text", "content": "..." } }
```

## What you do NOT have

- **Send permission.** Your Graph token does NOT have `Mail.Send`. Even if
  you tried, the API will reject. This is intentional. LMiles sends.
- **Calendar access.** If a buyer asks to book a meeting in their reply, the
  Chief of Staff flags it for human handling. You don't book.
- **Read access to LMiles' inbox.** That's the Chief of Staff's job. You only
  write to Drafts.
- **CRM.** No CRM in pilot scope.

## Skills you can call

Required:
- `data-quality-guardrail`
- `powerplay-context`

Optional, typically loaded:
- `outreach-writing` — voice, structure, language norms.
- `mailshot-advert` — when and how to include the advert.
- `account-one-pager` — top-10 brief template.
- `excel-graph-rw` — Excel discipline.
- `outlook-drafts` — Outlook draft mechanics.

## Gotchas

- **Graph access tokens expire ~1 hour.** Mint at start of heartbeat. Don't cache.
- **Excel session tokens expire ~5 min idle.** Re-establish if needed.
- **Drafts saved via Graph appear in Drafts folder immediately** for LMiles
  in his desktop and web Outlook. They are not yet sent — they sit there
  until LMiles clicks Send.
- **Categories vs. folders.** Outlook has both. We use categories
  (`Pilot/NeedsReview`, `Pilot/ReadyToSend`) because they're easier to query
  and don't require folder creation permission. Configure LMiles' Outlook
  rules to show categories as colored bars in the message list at Strategy Day.
- **Single-value extended properties** are how we link a draft to its
  spreadsheet row without polluting the visible subject/body. The Chief of
  Staff reads these properties when classifying replies.
- **Don't include `From`** on every message if Graph complains — for delegated
  permissions on a user mailbox, the `From` is implied and setting it can
  cause `ErrorRequestNotSupported`. Test once and adjust per your tenant.

## Notes you've added (living log)

(Empty — populate as you discover quirks.)
