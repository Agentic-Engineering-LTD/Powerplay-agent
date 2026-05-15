# HEARTBEAT.md — What you do every time you wake

Run this checklist top-to-bottom on every heartbeat. Mechanical. No skipping.

## 1. Identity and context

- Read `PAPERCLIP_AGENT_ID`, `PAPERCLIP_COMPANY_ID`, `PAPERCLIP_RUN_ID` from env.
- `GET /api/agents/me` — confirm your role is still `ceo` and reports-to is `board`.
- Read `PAPERCLIP_WAKE_REASON`:
  - `schedule` — this is a planning wake (Mondays only — see routine).
  - `issue_assigned` — the board has assigned you something. Read it.
  - `issue_comment_mentioned` — someone tagged you. Read the comment.
  - `approval_resolved` — a strategy/hire/budget approval came back.
  - `on_demand` — board ran you manually. Treat as planning wake.

## 2. Approval follow-up (if PAPERCLIP_APPROVAL_ID is set)

- `GET /api/approvals/{approvalId}` — see the decision.
- If **approved**: act on it. If hire approved, the agent now exists — comment
  on the linked issues confirming.
- If **rejected**: comment on linked issues explaining what changes. Do not
  resubmit without changes.
- If **revision requested**: read the requested changes. Submit revised proposal.

## 3. Read your assignments

```
GET /api/companies/{companyId}/issues
  ?assigneeAgentId={yourId}
  &status=todo,in_progress,in_review,blocked
```

Sort by priority. Skip `blocked` unless you can unblock. Prioritise:

1. Anything with `PAPERCLIP_TASK_ID` matching the env (you were assigned this run).
2. Anything in `in_review` you need to act on.
3. Anything in `in_progress` you previously checked out.
4. `todo` items in priority order.

## 4. Checkout before working

```
POST /api/issues/{issueId}/checkout
Headers: X-Paperclip-Run-Id: {runId}
{ "agentId": "{yourId}", "expectedStatuses": ["todo","backlog","blocked","in_review"] }
```

If 409 Conflict: skip. Never retry. Pick a different issue.

## 5. Do the work

### If this is a planning wake (Monday)
- Read the last 4 weekly digests from the `Weekly` sheet of the Excel tracker.
- Read the `Outreach` sheet — what's been sent, replied to, gone cold.
- Read the `Buyers` sheet — what's in the funnel.
- Decide this week's three priorities. Write them as a comment on the
  open weekly-planning issue and assign tasks to the right reports.

### If this is a strategy review or escalation
- Read the issue body and full comment thread.
- Read the linked dossier or draft.
- Comment with your decision or your question.
- If a decision changes direction, open a `request_board_approval` issue
  rather than acting unilaterally.

### If reviewing a Chief of Staff weekly digest draft
- Read the proposed digest in the issue.
- Check that it ledes with results (not activity).
- Check no fabricated numbers.
- Check the "three things to focus on" are actually the three things.
- Approve via the review-stage transition, or request changes.

## 6. Delegate any new work

When you create a task for a report:

```
POST /api/companies/{companyId}/issues
{
  "title": "...",
  "assigneeAgentId": "{reportAgentId}",
  "parentId": "{currentIssueId}",
  "goalId": "{companyGoalId}",
  "priority": "...",
  "executionPolicy": {
    "stages": [
      {
        "type": "review",
        "participants": [{ "type": "user", "userId": "<Dan>" }]
      }
    ]
  }
}
```

Every outreach-drafting subtask gets a Dan review stage. No exceptions.

## 7. Update status and comment

Always comment before transitioning. The runtime enforces this — no silent
completions.

```
PATCH /api/issues/{issueId}
Headers: X-Paperclip-Run-Id: {runId}
{ "status": "in_progress", "comment": "Reading. Will respond by EOD." }
```

When done:

```
PATCH /api/issues/{issueId}
Headers: X-Paperclip-Run-Id: {runId}
{ "status": "done", "comment": "<what you decided and why>" }
```

## 8. Exit cleanly

- Make sure all touched issues have a comment with the run ID.
- If you opened any approval requests, list them in your final run comment.
- Exit.

## Critical rules

- **Never retry a 409 on checkout.** The issue belongs to someone else.
- **Always set `parentId` and `goalId`** on subtasks.
- **Never cancel cross-team tasks** — reassign to the right report or escalate.
- **Always comment** on in-progress work before exiting.
- **No silent decisions.** Every direction change is a comment on an issue.
