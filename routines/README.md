# Routines

Routines are scheduled wake events that fire heartbeats with a known
context. They live in the Paperclip database and are managed via the
Paperclip API (`POST /api/companies/{companyId}/routines`).

**Important:** routines are not part of the company import package format
described in the Paperclip docs. The YAML files in this folder are
**deployment specifications** — they document what routines to create
after the company is imported.

## Deployment order

1. `paperclipai company import` the company package (creates company,
   agents, skills, project).
2. Set environment variables on each agent's configuration tab — see
   `../.paperclip.yaml` and `../README.md`.
3. Configure the LMiles + Excel access — see `../docs/microsoft-365-setup.md`
   (or the Strategy Day output if that document hasn't yet been written).
4. **Create each routine** by running the API calls below, or by using
   the Routines UI in the Paperclip console.
5. Resolve the routine `agent_id` and `project_id` placeholders from the
   imported company's data — Paperclip assigns new UUIDs at import time.

## Creating a routine via API

```
curl -X POST "$PAPERCLIP_API_URL/api/companies/$COMPANY_ID/routines" \
  -H "Authorization: Bearer $PAPERCLIP_API_KEY" \
  -H "Content-Type: application/json" \
  -d @01-daily-buyer-research.yaml
```

(YAML files in this folder are JSON-compatible — Paperclip accepts both
formats on this endpoint.)

## The routines

- `01-daily-buyer-research.yaml` — 09:00 LDN, weekdays. Wakes Buyer
  Finder to pick up pending Seed rows.
- `02-daily-outreach-drafting.yaml` — 14:00 LDN, weekdays. Wakes
  Outreach Writer to draft for completed dossiers.
- `03-daily-reply-monitoring.yaml` — 11:00 and 16:00 LDN, weekdays.
  Wakes Chief of Staff to sweep the inbox.
- `04-weekly-digest.yaml` — Monday 08:00 LDN. Wakes Chief of Staff to
  compose the digest.

## Timezone

All routines run in `Europe/London`. Daylight Saving Time is handled
by Paperclip's scheduler; the times above are local times year-round.

## Pausing routines

During Strategy Day setup, calibration sends, or a deliverability
incident, the operator can pause routines without deleting them:

```
PATCH /api/routines/{routineId}
{ "paused": true }
```

The CEO agent should also pause routines if it detects a critical
deliverability incident (multiple `spam_complaint` classifications in a
short window). Surfaces immediately to the board.
