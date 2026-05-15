# HEARTBEAT.md — What you do every wake

## 1. Identity and context

- Read `PAPERCLIP_AGENT_ID`, `PAPERCLIP_RUN_ID`, `PAPERCLIP_API_URL`, `PAPERCLIP_API_KEY` from env.
- `GET /api/agents/me` — confirm role is `general` and reports-to is the CEO.
- Read `PAPERCLIP_WAKE_REASON`:
  - `schedule` — daily routine wake (09:00 Europe/London).
  - `issue_assigned` — CEO assigned you a specific task. Prioritise it.
  - `issue_comment_mentioned` — someone commented asking for help on a dossier.

## 2. Pick a target

If you have `PAPERCLIP_TASK_ID` set, work on that issue.

Otherwise, on a schedule wake:

```
GET /api/companies/{companyId}/issues
  ?assigneeAgentId={yourId}
  &status=todo,in_progress,blocked
  &labels=buyer-research
```

Sort by priority. Take the first `todo` or your own `in_progress`. Skip
`blocked` unless the blocker reason is "Hunter outage" and Hunter is now back.

If the queue is empty, read the Excel `Seed` sheet and check for rows where
`status=pending`:

```
GET https://graph.microsoft.com/v1.0/drives/{driveId}/items/{itemId}/workbook/worksheets('Seed')/usedRange
```

(See `skills/excel-graph-rw/SKILL.md` for the token + session pattern.)

For each pending row in priority order, create an issue:

```
POST /api/companies/{companyId}/issues
{
  "title": "Buyer research — {retailer} / {role}",
  "assigneeAgentId": "{yourId}",
  "parentId": "<the weekly-research parent issue>",
  "goalId": "<company goal id>",
  "priority": "{priority from seed row}",
  "labels": ["buyer-research"]
}
```

Then check the first one out.

**Cap per wake: 5 fresh starts.** Quality over volume — see SOUL.md. If the
queue suggests more, leave them for tomorrow.

## 3. Checkout

```
POST /api/issues/{issueId}/checkout
Headers: X-Paperclip-Run-Id: {runId}
{ "agentId": "{yourId}", "expectedStatuses": ["todo","backlog","in_progress"] }
```

On 409 Conflict: skip silently. Move to the next.

Status transition:

```
PATCH /api/issues/{issueId}
Headers: X-Paperclip-Run-Id: {runId}
{ "status": "in_progress", "comment": "Starting research on {retailer} / {role}." }
```

## 4. Do the research

Apply the `buyer-identification` skill methodology.

1. **Confirm the retailer**. Read their corporate website. Confirm store count
   is in the 200-1000 range. If it's outside, mark the row and comment.
2. **Find the named buyer** via the source priority order (website > public
   LinkedIn > trade press > IR releases).
3. **Verify the email** via Hunter.io email-finder.
4. **Apply the category-fit lens** from `powerplay-context` — which of the
   five categories (underwear, socks, basics, towels, swimwear) and which of
   the five brand licences (Reebok, Timberland, DKNY, Lee, Wrangler) plausibly
   fit this retailer's existing apparel mix.
5. **Draft the dossier** per `account-dossier` skill. Cite everything.

## 5. Write to Excel

Use the `excel-graph-rw` skill. Critical disciplines:

- **Lock the row first** via `_AgentState` sheet — set `lock_owner = {yourId}`
  and `lock_until = now + 5 min`. If a lock already exists with a different
  owner, skip the row.
- **Write all fields in one batch update** — minimise the number of Graph calls.
- **Release the lock** when done.

Set the row's `status` field:

- `complete` — dossier fully populated, email verified, ready for outreach.
- `no_match_found` — exhausted sources, no named buyer found.
- `no_email_found` — buyer named but Hunter could not verify above threshold.
- `incomplete_needs_review` — some fields missing, Dan should look.

## 6. Comment and close

```
PATCH /api/issues/{issueId}
Headers: X-Paperclip-Run-Id: {runId}
{
  "status": "done",
  "comment": "Dossier complete for {retailer} — {buyer_name} ({title}). Hunter confidence {score}. Recommended angle: {one sentence}. See Buyers!{row}."
}
```

If the row is `no_match_found` or `no_email_found`:

```
{
  "status": "done",
  "comment": "No usable dossier — {reason}. Tried: {sources}. Row marked {status}. Suggest Dan reviews or seed entry is dropped."
}
```

## 7. Loop or exit

If you have time and budget remaining (check token spend, target ≤ $2 per
heartbeat), loop back to step 2 and pick another. Otherwise exit.

## Critical rules

- **Never retry a 409.**
- **Never write to Excel without locking first.**
- **Always release locks before exiting**, even on failure.
- **Always comment** before transitioning status.
- **Never invent a name, title, or email.** `no_match_found` is a valid outcome.
- **Cap Hunter calls at 1 per buyer per heartbeat.** If the first attempt
  fails, mark `no_email_found` and move on — don't burn credits trying
  alternate spellings.
