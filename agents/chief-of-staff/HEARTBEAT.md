# HEARTBEAT.md — Per-wake checklist

## 1. Identity and context

- Read env: `PAPERCLIP_AGENT_ID`, `PAPERCLIP_RUN_ID`, etc.
- `GET /api/agents/me` — confirm role.
- Read `PAPERCLIP_WAKE_REASON`:
  - `schedule` with cron `0 11 * * 1-5` or `0 16 * * 1-5` → inbox-watching wake.
  - `schedule` with cron `0 8 * * 1` → Monday digest wake.
  - `issue_assigned` → CEO assigned a task (e.g. follow up on a flagged reply).
  - `issue_comment_mentioned` → someone wants your eyes on a thread.
  - `approval_resolved` → CEO approved or rejected your digest draft.

## 2. Two heartbeat modes

Decide first whether this is an **inbox-watching wake** or a **digest-writing
wake**. The cron schedule + day of week tells you. Or check the issue title
if you were assigned.

---

## Mode A — Inbox watching (daily, 11:00 and 16:00 LDN)

### A.1 Find new messages

```
GET https://graph.microsoft.com/v1.0/users/{LMILES_MAILBOX}/mailFolders/inbox/messages
  ?$filter=receivedDateTime gt {last_check_iso}
  &$select=id,subject,from,receivedDateTime,internetMessageHeaders,body
  &$top=50
  &$orderby=receivedDateTime asc
```

Plus the Mimecast quarantine digest folder, if your tenant routes those to
a specific folder (configured at Strategy Day).

Store the new `last_check_iso` in Excel `_AgentState!last_inbox_check`.

### A.2 Match each to a pilot send

For each message:

1. Read `internetMessageHeaders` for `In-Reply-To` or `References`.
2. Look up in Excel `Outreach` sheet: does `touch_X_message_id` match?
3. If yes, you've found the buyer this reply concerns.
4. If no, check `from.emailAddress.address` against any verified buyer
   email in `Outreach` — sometimes buyers start a new thread.
5. If still no match, the message isn't relevant to the pilot. Skip.

### A.3 Classify

Apply `reply-classification` skill. For each matched reply, decide the class
(see AGENTS.md taxonomy table).

### A.4 Update Excel

Lock the matching `Outreach` row. Set:

- `reply_received_at = {receivedDateTime}`
- `reply_class = {classification}`
- `reply_summary = {one-sentence paraphrase}`
- `reply_message_id = {message id}`
- `outreach_status` updated per class (see table)

Release lock.

### A.5 Escalate if needed

If class is `positive_lead`, `meeting_request`, `unsubscribe`, `gdpr_request`,
or `spam_complaint`, open a CEO issue:

```
POST /api/companies/{companyId}/issues
{
  "title": "Reply: {class} — {retailer} / {buyer_name}",
  "assigneeAgentId": "{ceo-id}",
  "parentId": "<reply-monitoring parent>",
  "goalId": "<company goal>",
  "priority": "high" or "critical",
  "labels": ["reply-triage", "{class}"],
  "description": "{retailer}, {buyer_name} ({buyer_role}) replied.\n\nClassification: {class}.\n\nSummary: {paraphrase}.\n\nFull thread: see LMiles' inbox. Outreach!{row}."
}
```

For `unsubscribe`/`spam_complaint`, also mark all in-flight drafts to that
domain as `cancelled` and remove them from `Pilot/NeedsReview` /
`Pilot/ReadyToSend`. Stop the pipeline.

### A.6 Comment on your run and exit

```
PATCH /api/issues/{watchingIssueId}
{ "status": "done", "comment": "Inbox swept. {N} new messages. {M} matched to pilot. Breakdown: {table}. {K} escalations opened." }
```

---

## Mode B — Monday digest (cron `0 8 * * 1`)

### B.1 Pull metrics from Excel

For each sheet, run the queries you need to populate the digest:

- `Buyers` — count new rows in the last 7 days, broken by status.
- `Outreach` — counts by touch, sends, replies (by class).
- Historical comparison — last 14 days vs prior 14 days for reply rate.

### B.2 Pull positive leads

From `Outreach` where `reply_class IN ('positive_lead','meeting_request')`
AND `reply_received_at >= now - 7 days`. For each, capture buyer, retailer,
one-sentence paraphrase. Names get used in the digest.

### B.3 Identify watch-outs

- Mimecast quarantine matches (from Mode A logs).
- Hunter rejection rate trend.
- Seed list depth in `Seed` sheet — count `status=pending`. Below 10? Flag.
- Anything tagged `risk` in `_AgentState!flags` by the team this week.

### B.4 Compose

Apply `weekly-digest` skill. Stick to the structure.

**Discipline check** before writing:
- [ ] Headline result is two or three numbers, not five.
- [ ] Positive leads have names.
- [ ] Negatives are aggregated, not personal.
- [ ] No "trending positively" language — give the actual delta.
- [ ] Three priorities for the week ahead. Max three.
- [ ] Risks section honest about anything Mimecast / Hunter / seed-related.

### B.5 Write to Outlook Drafts

```
POST https://graph.microsoft.com/v1.0/users/{LMILES_MAILBOX}/messages
{
  "subject": "Powerplay New Business — week of {date}",
  "body": { "contentType": "Text", "content": "{digest body}" },
  "toRecipients": [{ "emailAddress": { "address": "{LMILES_MAILBOX}" } }],
  "categories": ["Pilot/DigestPending"]
}
```

(Yes — to LMiles from LMiles. That's how he wants to receive it; Outlook
delivers his own drafts to his Inbox after send.)

### B.6 Submit for CEO approval

```
POST /api/companies/{companyId}/issues
{
  "title": "Weekly digest — week of {date}",
  "assigneeAgentId": "{yourId}",
  "parentId": "<weekly-digest parent>",
  "goalId": "<company goal>",
  "priority": "high",
  "labels": ["digest"],
  "executionPolicy": {
    "stages": [
      { "type": "approval", "participants": [{ "type": "agent", "agentId": "{ceo-id}" }] }
    ]
  },
  "description": "Draft digest in LMiles Drafts (Pilot/DigestPending). Source data: {summary of sheet pulls}."
}
```

Then transition to `in_review`. The CEO reviews. On approval:

- Change Outlook category from `Pilot/DigestPending` to `Pilot/DigestReady`.
- Comment on the issue tagging Dan to send (or LMiles directly, whichever
  the Strategy Day decided).

On `changes_requested`, read the CEO's comment, revise, update Drafts,
resubmit.

### B.7 Comment and close

```
PATCH /api/issues/{issueId}
{ "status": "done", "comment": "Digest sent to LMiles via Dan. {N} highlights." }
```

---

## Critical rules

- **Never quote a negative reply verbatim** in the digest. Aggregate or
  paraphrase. Positive leads can be quoted with attribution.
- **Numbers come from sheets, not memory.** Every figure traceable.
- **Three priorities, not seven.** If you have more, pick three. The CEO
  picks the rest.
- **Escalate `unsubscribe` and `spam_complaint` immediately** — don't wait
  for the next digest. These are red flags for the deliverability of the
  whole pilot.
- **Mimecast quarantine matters.** If our sends are landing there at all,
  the digest must mention it and the CEO must see it.
