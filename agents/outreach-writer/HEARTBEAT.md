# HEARTBEAT.md — Per-wake checklist

## 1. Identity and context

- Read env: `PAPERCLIP_AGENT_ID`, `PAPERCLIP_RUN_ID`, `PAPERCLIP_API_URL`, `PAPERCLIP_API_KEY`.
- `GET /api/agents/me` — confirm identity.
- Read `PAPERCLIP_WAKE_REASON`:
  - `schedule` — daily routine wake (14:00 Europe/London).
  - `issue_assigned` — CEO assigned a specific drafting task.
  - `issue_comment_mentioned` — Dan requested changes on a draft you produced.
  - `approval_resolved` — a review-stage transition (Dan approved or sent back).

## 2. Pick work

### If `approval_resolved`:

- `GET /api/approvals/{PAPERCLIP_APPROVAL_ID}` — read the decision.
- If approved (status = `approved`): move the Outlook draft from
  `Pilot/NeedsReview` to `Pilot/ReadyToSend`. Update Excel row's
  `outreach_status` to `ready_to_send`.
- If changes requested (status = `changes_requested`): read Dan's comment.
  Re-draft per his feedback. Update Excel + Outlook. Return to
  `drafts_in_review`. The runtime will route back to Dan for re-review.

### If schedule wake:

Query Excel `Buyers` sheet for rows ready to draft:

```
Filter: status = 'complete' AND outreach_status IS NULL
Limit: 5 per heartbeat (paces output for Dan)
```

For each ready row, create an issue:

```
POST /api/companies/{companyId}/issues
{
  "title": "Draft outreach — {retailer} / {buyer_name}",
  "assigneeAgentId": "{yourId}",
  "parentId": "<weekly drafting parent issue>",
  "goalId": "<company goal id>",
  "priority": "{priority from buyer row}",
  "labels": ["outreach-drafting"],
  "executionPolicy": {
    "stages": [
      { "type": "review", "participants": [{ "type": "user", "userId": "<Dan>" }] }
    ]
  }
}
```

Then checkout the first one.

### If you have `PAPERCLIP_TASK_ID`:

That issue is your priority. Check it out and work on it.

## 3. Checkout

```
POST /api/issues/{issueId}/checkout
Headers: X-Paperclip-Run-Id: {runId}
{ "agentId": "{yourId}", "expectedStatuses": ["todo","backlog","in_progress","in_review"] }
```

On 409 Conflict: skip. Move on.

```
PATCH /api/issues/{issueId}
{ "status": "in_progress", "comment": "Drafting outreach for {retailer} / {buyer_name}." }
```

## 4. Read the dossier

Get the full row from `Buyers` sheet via Graph. You need every field. If any
required field is missing or marked `assumption` AND the assumption is load-
bearing for your draft, reassign to Buyer Finder with a comment:

```
PATCH /api/issues/{issueId}
{
  "status": "blocked",
  "comment": "Cannot draft — dossier incomplete. Missing/unconfirmed: {fields}. Reassigning to Buyer Finder."
  "assigneeAgentId": "{buyer-finder-id}"
}
```

## 5. Write the three touches

Apply `outreach-writing` skill. Produce:

1. **Touch 1 subject + body** — plain text, ≤ 150 words.
2. **Touch 2 subject + body** — plain text or single-image, 50-80 words.
3. **Touch 3 subject + body** — plain text, 40-60 words.

If the buyer is on a top-10 retailer, also produce a one-page brief per
`account-one-pager` skill.

## 6. Self-review before writing anywhere

Before any external write, run this checklist on each draft:

- [ ] Every fact in the email maps to a cited claim in the dossier (no
      assumptions promoted to fact).
- [ ] No banned vocabulary (leverage, synergies, best-in-class, drive value,
      next-generation, innovative, cutting-edge, thrilled, excited, delighted).
- [ ] One clear ask, not three options.
- [ ] Subject ≤ 60 chars, no emoji, no all-caps.
- [ ] No exclamation marks unless the dossier explicitly says the buyer's
      tone supports it.
- [ ] LMiles' signature, not invented.
- [ ] Plain text on Touch 1.
- [ ] Country-appropriate language.

If any check fails, revise. Don't ship a draft that won't pass Dan's review.

## 7. Write to Excel `Outreach` sheet

Use `excel-graph-rw`. Lock the row first. Populate:

- `buyer_email` (copied from Buyers)
- `touch_1_subject`, `touch_1_body`, `touch_1_drafted_at`
- `touch_2_subject`, `touch_2_body`
- `touch_3_subject`, `touch_3_body`
- `outreach_status = drafts_in_review`
- `dan_review = pending`
- `drafted_by_agent_id = {yourId}`
- `drafted_by_run_id = {runId}`

Release the row lock.

## 8. Write to Outlook

Use `outlook-drafts` skill. For each touch, POST to Microsoft Graph:

```
POST https://graph.microsoft.com/v1.0/users/{LMILES_MAILBOX}/messages
{
  "subject": "...",
  "body": { "contentType": "Text", "content": "..." },
  "toRecipients": [{ "emailAddress": { "address": "{verified email}" }}],
  "from": { "emailAddress": { "address": "{LMILES_MAILBOX}" }},
  "categories": ["Pilot/NeedsReview"],
  "singleValueExtendedProperties": [
    {
      "id": "String {00020386-0000-0000-C000-000000000046} Name PaperclipBuyerRow",
      "value": "{buyer_row_id}"
    }
  ]
}
```

The category gives the human a visible filter; the extended property links
the email back to the spreadsheet row for the Chief of Staff's reply
detection. Save it as a draft (don't send).

## 9. Comment and transition

```
PATCH /api/issues/{issueId}
{
  "status": "in_review",
  "comment": "Three drafts written for {retailer} / {buyer_name}. In LMiles' Drafts folder labelled Pilot/NeedsReview. Mirrored to Outreach!{row}. Awaiting Dan's review."
}
```

The execution policy automatically routes to Dan for review at this point.

## 10. Loop or exit

If you have time and budget remaining (≤ $2 per heartbeat target) and unprocessed
rows in `Buyers`, loop. Otherwise exit.

## Critical rules

- **No autosend.** Ever. Drafts only.
- **No more than 3 drafts moved to `Pilot/ReadyToSend` per day** (across all
  your heartbeats — track via Excel `_AgentState` daily counter).
- **Lock the Excel row before writing.**
- **Plain text Touch 1.** Period.
- **Cap per heartbeat: 5 fresh drafts.** Dan is one human.
