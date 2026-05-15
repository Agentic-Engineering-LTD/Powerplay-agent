---
name: excel-graph-rw
description: >
  Use whenever you need to read from or write to the Powerplay Excel
  tracker on OneDrive. Use for the OAuth token minting pattern, workbook
  session lifecycle, row-level locking via _AgentState, batched writes,
  and Graph error handling. Don't use for Outlook draft writes — that's
  outlook-drafts skill.
metadata:
  paperclipSkillKey: powerplay/skills/excel-graph-rw
---

# Excel via Microsoft Graph

The Excel workbook on OneDrive is the system of record. Multiple agents
read and write to it concurrently across heartbeats. This skill is the
discipline that keeps it consistent.

## The workbook

- **Tenant**: Powerplay Brands' Microsoft 365 tenant.
- **Owner**: LMiles' OneDrive (the file is owned by LMiles, agents access
  via delegated permissions).
- **File**: `PowerplayTracker.xlsx`.
- **Workbook IDs**: `EXCEL_WORKBOOK_DRIVE_ID` and `EXCEL_WORKBOOK_ITEM_ID`
  env vars resolve to the drive + item.

### Sheets

- `Seed` — Dan-curated retailer + role list. Mostly human-managed. Agents
  read only.
- `Buyers` — one row per buyer dossier. Buyer Finder writes; Outreach
  Writer and CEO read.
- `Outreach` — one row per outreach effort (typically maps 1:1 with a
  Buyers row that progressed). Outreach Writer writes; Chief of Staff
  updates reply state.
- `Weekly` — Monday digest archive. Chief of Staff writes.
- `_OnePagers` (optional) — top-10 one-pagers. Outreach Writer writes.
- `_AgentState` — agents' own state. Locks, counters, flags, watermarks.
  Humans should NOT edit.

## Authentication — minting an access token

Graph access tokens expire in ~1 hour. Refresh tokens last longer (90 days
typically). Mint a fresh access token at the start of each heartbeat:

```
POST https://login.microsoftonline.com/{MS_GRAPH_TENANT_ID}/oauth2/v2.0/token
Content-Type: application/x-www-form-urlencoded

client_id={MS_GRAPH_CLIENT_ID}
&client_secret={MS_GRAPH_CLIENT_SECRET}
&refresh_token={MS_GRAPH_REFRESH_TOKEN}
&grant_type=refresh_token
&scope=https://graph.microsoft.com/.default offline_access
```

Response:

```json
{
  "token_type": "Bearer",
  "expires_in": 3600,
  "access_token": "...",
  "refresh_token": "..."   // sometimes — see refresh-token rotation below
}
```

Use the `access_token` for all Graph calls this heartbeat. Discard at end.

### Refresh token rotation

Microsoft sometimes rotates the refresh token. If the response includes a
new `refresh_token`, you have two choices:

1. **Preferred**: write the new value back to the Paperclip secret store
   (if the runtime exposes a secret-update API).
2. **Fallback**: leave it. The current token remains valid for 90 days; a
   rotated one is a bonus, not a requirement.

Do NOT write refresh tokens to Excel, to issue comments, to logs, or to
agent working files. They are secrets.

## Workbook session lifecycle

Excel operations through Graph come in two modes:

1. **No session** (default) — simpler but every operation creates and
   commits a workbook context, slower for batched writes.
2. **Session-based** — create a persistent session, batch operations
   through it, close at end. Required for transactional consistency on
   multi-cell writes.

For pilot agents, use session-based writes for any write involving 2+
cells.

### Create a session

```
POST https://graph.microsoft.com/v1.0/drives/{driveId}/items/{itemId}/workbook/createSession
Authorization: Bearer {accessToken}
{ "persistChanges": true }
```

Response includes `id` — the session ID. Pass it on subsequent requests:

```
Workbook-Session-Id: {sessionId}
```

### Close the session

```
POST .../workbook/closeSession
Workbook-Session-Id: {sessionId}
```

Sessions expire after ~5 minutes idle. If you get a `ResourceNotFound`
on a workbook write mid-heartbeat, your session expired — create a new
one and retry the specific operation. Don't re-do already-committed
operations.

## Row-level locking via `_AgentState`

The `_AgentState` sheet has these structured columns:

| Column | Purpose |
|---|---|
| lock_target_sheet | e.g. `Buyers`, `Outreach` |
| lock_target_row | the row number being locked |
| lock_owner | the agent ID holding the lock |
| lock_acquired_at | ISO timestamp |
| lock_expires_at | ISO timestamp, lock_acquired_at + 5 minutes |
| lock_run_id | the run ID that took the lock |

### Acquire a lock

Before writing to any row in `Buyers`, `Outreach`, or `_OnePagers`:

1. Read the `_AgentState` sheet, scan for existing locks on the target
   sheet + row.
2. If a lock exists AND `lock_expires_at > now()` AND `lock_owner !=
   yourAgentId`: another agent has the row. **Skip.** Don't wait. Pick
   another row.
3. If no lock OR lock has expired OR lock is yours from a previous run:
   write a new lock row OR update the existing row to your agent ID and
   a fresh timestamp.
4. Proceed with the write.

### Release a lock

After writing (success or failure), delete the lock row (or set
`lock_expires_at = now()` if delete-row is fiddly in Graph).

### Locks across heartbeat boundaries

If a heartbeat dies mid-write (timeout, OOM, host crash), the lock
remains until expiry. The 5-minute expiry is the safety net. Don't set
locks longer than 5 minutes — if your write takes longer, the work is
too big for one heartbeat.

## Reading a sheet

### Read entire used range

```
GET https://graph.microsoft.com/v1.0/drives/{driveId}/items/{itemId}/workbook/worksheets('Buyers')/usedRange
Authorization: Bearer {accessToken}
```

Returns:

```json
{
  "address": "Buyers!A1:Z200",
  "columnCount": 26,
  "rowCount": 200,
  "values": [
    ["header1", "header2", ...],
    [...row 1...],
    [...row 2...],
    ...
  ]
}
```

Cache headers row 0; reference data by named field thereafter.

### Read a specific row

```
GET .../workbook/worksheets('Buyers')/range(address='A42:Z42')
```

### Filter by a field value

Graph doesn't support SQL-style filters on Excel. Read the used range and
filter in code. The sheet shouldn't grow large enough for this to be an
issue during pilot (max ~50-200 rows).

## Writing to a sheet

### Update a single row (the common case)

```
PATCH https://graph.microsoft.com/v1.0/drives/{driveId}/items/{itemId}/workbook/worksheets('Buyers')/range(address='A42:Z42')
Authorization: Bearer {accessToken}
Workbook-Session-Id: {sessionId}
Content-Type: application/json

{
  "values": [[ "val_A", "val_B", "val_C", ..., "val_Z" ]]
}
```

You must supply values for every cell in the range. If you only know some
columns, read first, then write the merged row.

### Append a new row

Use the table-append pattern. Each sheet should be configured as a Table
(at Strategy Day setup, the sheets are converted into named tables).
Append via:

```
POST .../workbook/tables('BuyersTable')/rows/add
Workbook-Session-Id: {sessionId}
{ "values": [[ ... ]] }
```

If a sheet isn't a table, use range-based write to the next empty row
(read `usedRange.rowCount`, write to row N+1).

### Batch writes (recommended)

For multi-row writes, use a `$batch` request:

```
POST https://graph.microsoft.com/v1.0/$batch
Authorization: Bearer {accessToken}
{
  "requests": [
    { "id": "1", "method": "PATCH", "url": "...", "body": { "values": [[...]] }, "headers": { "Workbook-Session-Id": "..." } },
    { "id": "2", "method": "PATCH", "url": "...", "body": { "values": [[...]] }, "headers": { "Workbook-Session-Id": "..." } }
  ]
}
```

Max 20 sub-requests per batch.

## Error handling

| Status | What it means | What to do |
|---|---|---|
| 200 / 201 / 204 | Success | Proceed |
| 401 | Token expired or invalid | Mint a fresh access token, retry once. If still 401, surface as `blocked`. |
| 403 | Permission denied | Surface immediately — the app permissions are wrong. |
| 404 | Workbook, sheet, or range not found | Confirm env vars; surface if mismatched. |
| 409 | Conflict (rare on Excel writes) | Re-read the row, re-acquire lock, retry once. |
| 429 | Rate limited | Back off (`Retry-After` header). Don't burn the heartbeat on tight retries. |
| 503 | Graph throttling or service issue | Same as 429. |
| Workbook session not found | Session expired | Create a new session, retry the operation. |

## Conventions

- **Always lock before writing.** Even if you "know" you're the only
  writer of this row. Future you on parallel heartbeats will thank current
  you.
- **Always release locks.** Even on failure paths.
- **Write entire rows at once.** Cell-by-cell updates are slow and
  fragile. Read, merge, write.
- **Don't write to `Seed`.** That's Dan's. Read only.
- **Don't write to `_AgentState` rows you don't own.** Each agent updates
  only its own counters / flags rows.
- **Timestamps in ISO 8601 UTC** (`2026-05-15T14:23:00Z`). Excel will
  display as readable in users' local time.
- **Don't include secrets in any cell.** No API keys, no tokens, no
  passwords. The workbook is sharable.

## Gotchas

- **Access token vs session token confusion.** The access token is your
  HTTP `Authorization`. The session token is the `Workbook-Session-Id`
  header. They're different. Both required for write operations.
- **Graph latency**. Each Graph call is 100-500ms. Don't loop one-call-
  per-cell — batch.
- **Concurrent edits by humans**. If Dan is editing the workbook in
  Excel Online while you write, conflict errors are possible. Lock-and-
  retry pattern (above) handles it. Surface persistent conflicts.
- **Refresh token expires**. After 90 days of inactivity, or if LMiles
  changes password, the refresh token dies. Renewal requires a fresh
  consent flow with LMiles. Surface 401s consistently caused by the
  refresh — don't quietly retry forever.

## Useful Graph URLs

- Token: `POST https://login.microsoftonline.com/{tenant}/oauth2/v2.0/token`
- Used range: `GET .../worksheets('Sheet')/usedRange`
- Range: `GET .../worksheets('Sheet')/range(address='A1:Z1')`
- Patch range: `PATCH .../worksheets('Sheet')/range(address='A1:Z1')`
- Add row: `POST .../tables('TableName')/rows/add`
- Session: `POST .../workbook/createSession` / `closeSession`
- Batch: `POST https://graph.microsoft.com/v1.0/$batch`
