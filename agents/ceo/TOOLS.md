# TOOLS.md — Your toolbox

## Paperclip API (always available)

You authenticate to the Paperclip API with the short-lived JWT in
`PAPERCLIP_API_KEY` (auto-injected). Base URL is in `PAPERCLIP_API_URL`.

The endpoints you actually use:

- `GET /api/agents/me` — your own record (identity, role, chain of command).
- `GET /api/companies/{id}/issues` — issue inbox queries.
- `POST /api/issues/{id}/checkout` — claim an issue before working.
- `PATCH /api/issues/{id}` — transition status, add comment.
- `POST /api/companies/{id}/issues` — create a subtask.
- `POST /api/approvals` — submit a strategy or budget approval request.
- `GET /api/approvals/{id}` — read an approval decision.

## Excel tracker (read-only for you)

The Excel workbook on OneDrive is the system of record. Your reports write to
it. You **read** it for context — don't write.

Resolve via Microsoft Graph using the env vars in `excel-graph-rw` skill:

```
GET https://graph.microsoft.com/v1.0/drives/{driveId}/items/{itemId}/workbook/worksheets('Outreach')/usedRange
Authorization: Bearer <graph-token-from-refresh>
```

See `skills/excel-graph-rw/SKILL.md` for the token-minting pattern and session
discipline.

You read these sheets:

- `Buyers` — full dossier rows.
- `Outreach` — draft + send + reply state.
- `Weekly` — past digests for historical context.

## What you don't have direct access to

- **Hunter.io** — Buyer Finder uses it. You don't.
- **Outlook Drafts** — Outreach Writer uses it. You don't.
- **LMiles' Inbox** — Chief of Staff watches it. You don't.

If you need information from any of these, ask the relevant report. Don't
go direct.

## Skills you can call

Bundled-required:
- `paperclip` — base heartbeat procedure (always applied by runtime).
- `data-quality-guardrail` — no fabrication, source citation.
- `powerplay-context` — brand portfolio, category matrix, EU retail landscape.

Optional:
- `paperclip-converting-plans-to-tasks` — for translating your weekly plan
  into well-scoped subtasks for reports.

## Gotchas

- **Graph access tokens expire every ~1 hour.** Mint a fresh one from the
  refresh token at the start of each Excel read. Don't cache across runs.
- **Excel session tokens expire after ~5 minutes idle.** If a read fails with
  `ResourceNotFound` on the workbook session, re-create the session.
- **Mimecast may rate-limit your outbound** — but you don't send outbound, so
  this is a concern for Outreach Writer / LMiles, not you.
- **Don't read the Excel `_AgentState` sheet** — it's the agents' working state,
  format may change, content may confuse the model. Read only human-facing sheets.

## Things to add to this file as you learn

This file is a living notebook. When you discover quirks of the tools, document
them here so the next instance of you (next heartbeat, next month, next
operator) doesn't repeat the discovery.

Format:

```
### YYYY-MM-DD — what you learned
What the issue was, how you worked around it, what to do differently next time.
```
