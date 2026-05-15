# Powerplay New Business — Paperclip Company Package

A complete deployable Paperclip company configuration for the Powerplay
Brands 3-month EU new-business pilot. Four AI agents, twelve skills, four
scheduled routines, one project, all wired to Microsoft 365 + Hunter.io.

This is the package Jon Miles (Agentic Engineering) hands to Paperclip
at deploy time. Customer-facing solution proposal lives separately
(`Powerplay_Brands_Pilot_Proposal.docx`).

---

## What's in the package

```
powerplay-newbiz/
├── COMPANY.md                          # Company definition + goal + governance
├── .paperclip.yaml                     # Adapters, env vars, budgets, defaults
├── projects/
│   └── eu-pilot/
│       └── PROJECT.md                  # The single project for the pilot
├── agents/
│   ├── ceo/                            # Chief Executive — strategy + sign-off
│   ├── buyer-finder/                   # Researches and verifies named buyers
│   ├── outreach-writer/                # Drafts emails + one-pagers
│   └── chief-of-staff/                 # Inbox watcher + Monday digest
├── skills/                             # 12 reusable instruction bundles
│   ├── data-quality-guardrail/         # (required) no-fabrication discipline
│   ├── powerplay-context/              # (required) brand/category knowledge
│   ├── buyer-identification/
│   ├── hunter-io/
│   ├── account-dossier/
│   ├── outreach-writing/
│   ├── mailshot-advert/
│   ├── account-one-pager/
│   ├── excel-graph-rw/
│   ├── outlook-drafts/
│   ├── reply-classification/
│   └── weekly-digest/
└── routines/                           # 4 scheduled wake configurations
    ├── README.md                       # Important — routines are created post-import
    ├── 01-daily-buyer-research.yaml
    ├── 02-daily-outreach-drafting.yaml
    ├── 03-daily-reply-monitoring.yaml
    └── 04-weekly-digest.yaml
```

Each agent folder contains the full multi-file bundle:
- `AGENT.md` — metadata frontmatter + operating manual
- `SOUL.md` — who the agent is
- `HEARTBEAT.md` — per-wake checklist
- `TOOLS.md` — toolbox, gotchas, living notes

---

## Deployment steps

### 1. Pre-deploy with Powerplay (Strategy Day)

Before any deployment, the Strategy Day with LMiles and Dan covers:

- [ ] Lock the success metrics (reply rate target, meetings target,
      cycle-time target). Update `COMPANY.md` goal section.
- [ ] Lock the country group(s) for pilot scope.
- [ ] Confirm the seed list shape and have Dan deliver the first 30-50 rows.
- [ ] Confirm the LMiles signature, including French/German/Italian
      variants if multi-language outreach. Update `outreach-writing` skill.
- [ ] Get Powerplay IT to register the Azure AD app and grant consent
      (LMiles' consent flow). Permissions:
      - `Files.ReadWrite` (the tracker workbook on OneDrive)
      - `Mail.ReadWrite` (LMiles' Drafts, scoped)
      - `Mail.Read` (LMiles' Inbox, scoped)
- [ ] Mimecast walkthrough — confirm pilot mailbox can send and receive
      at expected pilot volume without quarantine issues.
- [ ] Hunter.io Growth subscription set up in a Powerplay account.
- [ ] Anthropic API key set up in a Powerplay account.
- [ ] Sign off on the `powerplay-context` skill — every "TO CONFIRM AT
      STRATEGY DAY" marker gets a real answer.

Outputs of Strategy Day feed back into the package:
- Updated `powerplay-context/SKILL.md` (brand licence scope, competitors,
  proof points).
- Updated `COMPANY.md` goal section (with the locked success metric).
- Updated `outreach-writing/SKILL.md` if any country-specific language
  conventions change.
- Initial Excel tracker workbook created with sheets `Seed`, `Buyers`,
  `Outreach`, `Weekly`, `_OnePagers`, `_AgentState`.

### 2. Set up the Excel tracker

Create `PowerplayTracker.xlsx` on LMiles' OneDrive with the sheets and
table structures described in `projects/eu-pilot/PROJECT.md`. Set each
sheet to a named table:

| Sheet | Table name | Header row |
|---|---|---|
| `Seed` | `SeedTable` | retailer, country, role, priority, status, notes |
| `Buyers` | `BuyersTable` | (full schema in `skills/account-dossier/SKILL.md`) |
| `Outreach` | `OutreachTable` | (per `skills/outreach-writing/SKILL.md` and `reply-classification`) |
| `Weekly` | `WeeklyTable` | week_of, headline, activity_json, replies_json, priorities_json |
| `_OnePagers` | `OnePagersTable` | retailer, country, brief_markdown, last_updated_at, author_agent_id, priority |
| `_AgentState` | `_AgentStateTable` | (per `skills/excel-graph-rw/SKILL.md`) |

A template `PowerplayTracker.xlsx` should be produced at Strategy Day
and added to this repo at `docs/template-tracker.xlsx`.

### 3. Set Outlook categories on LMiles' mailbox

Create the six pilot categories with distinct colours, per
`skills/outlook-drafts/SKILL.md`:

- `Pilot/NeedsReview` (orange)
- `Pilot/ReadyToSend` (green)
- `Pilot/Sent` (grey)
- `Pilot/Replies` (purple)
- `Pilot/DigestPending` (yellow)
- `Pilot/DigestReady` (green)

Optionally configure Outlook rules to show colour-coded category bars
in the message list.

### 4. Import the company package into Paperclip

```
paperclipai company import \
  --packageDir ./powerplay-newbiz \
  --apiUrl $PAPERCLIP_API_URL \
  --apiKey $PAPERCLIP_API_KEY
```

This creates:
- The company `powerplay-newbiz` with the goal text from `COMPANY.md`.
- The project `eu-pilot` from `projects/eu-pilot/PROJECT.md`.
- Four agents from `agents/{ceo,buyer-finder,outreach-writer,chief-of-staff}`.
- Twelve skills from `skills/*`.
- Adapter declarations, env var manifest, budget shape from `.paperclip.yaml`.

### 5. Set the secret values

For each env var declared in `.paperclip.yaml` with `secret: true`, set the
real value via Paperclip's secret store. The CLI:

```
paperclipai secrets set --company $COMPANY_ID --name ANTHROPIC_API_KEY --value 'sk-ant-...'
paperclipai secrets set --company $COMPANY_ID --name HUNTER_API_KEY --value '...'
paperclipai secrets set --company $COMPANY_ID --name MS_GRAPH_CLIENT_SECRET --value '...'
paperclipai secrets set --company $COMPANY_ID --name MS_GRAPH_REFRESH_TOKEN --value '...'
```

And the non-secret env vars:

```
paperclipai env set --company $COMPANY_ID --name MS_GRAPH_TENANT_ID --value '...'
paperclipai env set --company $COMPANY_ID --name MS_GRAPH_CLIENT_ID --value '...'
paperclipai env set --company $COMPANY_ID --name EXCEL_WORKBOOK_DRIVE_ID --value '...'
paperclipai env set --company $COMPANY_ID --name EXCEL_WORKBOOK_ITEM_ID --value '...'
paperclipai env set --company $COMPANY_ID --name LMILES_MAILBOX --value 'LMiles@powerplaybrands.com'
paperclipai env set --company $COMPANY_ID --name DAN_EMAIL --value '...@powerplaybrands.com'
```

(The CLI command names above are illustrative — verify against your
Paperclip CLI version.)

### 6. Create the routines

The four YAML files in `routines/` describe routines that need creating
via the Paperclip API after import. See `routines/README.md`.

Resolve `agent_id` and `project_id` placeholders from the imported
company's API responses. Roughly:

```
COMPANY_ID=$(paperclipai company list --filter slug=powerplay-newbiz --json | jq -r '.[0].id')
BUYER_FINDER_ID=$(paperclipai agent list --company $COMPANY_ID --filter slug=buyer-finder --json | jq -r '.[0].id')
PROJECT_ID=$(paperclipai project list --company $COMPANY_ID --filter slug=eu-pilot --json | jq -r '.[0].id')

# Substitute placeholders and POST each routine
for f in routines/*.yaml; do
  jq --arg af "$BUYER_FINDER_ID" --arg pf "$PROJECT_ID" \
    'walk(if type == "string" then gsub("REPLACE_WITH_BUYER_FINDER_AGENT_ID"; $af) | gsub("REPLACE_WITH_EU_PILOT_PROJECT_ID"; $pf) else . end)' \
    $f | curl -X POST ".../routines" -H ... -d @-
done
```

(Cleaner: write a deploy script — see `docs/deploy.sh` if you build one.)

All four routines start `paused: true`. Activate them after the
calibration phase (Week 1).

### 7. Calibration phase (Week 1)

Before any routines activate:

1. Manually wake the Buyer Finder once via the Paperclip UI. Confirm it
   reads `Seed`, calls Hunter, writes to `Buyers`, releases the lock.
2. Manually wake the Outreach Writer once. Confirm it reads a completed
   `Buyers` row, drafts three touches, writes them to `Outreach`, posts
   drafts to `Pilot/NeedsReview` in Outlook.
3. Dan reviews the calibration drafts in Outlook + Excel.
4. Make 5-10 drafts iteratively, refining `outreach-writing` skill
   until the voice and structure are right.
5. Manually wake the Chief of Staff in inbox-watcher mode. Confirm it
   reads new messages, matches replies (test with a calibration
   reply from a Dan-owned mailbox), classifies, updates the row.
6. Manually wake the Chief of Staff in digest mode. Review the draft.

When all five tests pass cleanly, flip the routines from `paused: true`
to `paused: false`. The pilot is live.

### 8. Ongoing operation

- **CEO** runs event-driven (no schedule) — reacts to assignments and
  approvals from the board.
- **Buyer Finder** wakes 09:00 LDN weekdays.
- **Outreach Writer** wakes 14:00 LDN weekdays.
- **Chief of Staff** wakes 11:00 and 16:00 LDN weekdays (inbox sweep)
  and 08:00 LDN Mondays (digest).

Budgets are capped at the company level ($200/mo); individual agent caps
are in `.paperclip.yaml`. Hard-stop is enabled — agents pause at 100%
spend rather than overspend.

---

## Open items at the time of package creation

These are the **TO CONFIRM AT STRATEGY DAY** markers throughout the skills:

1. **`powerplay-context/SKILL.md`** — brand licence scope per brand (territories,
   categories, exclusivity, expiry), plausible competitors, proof points
   (existing retailer references where Powerplay has reference permission),
   country-language posture per market, geography starter bundle.

2. **`outreach-writing/SKILL.md`** — LMiles' actual signature block.
   Per-country language confirmation. Sample of LMiles' actual writing
   voice for fidelity.

3. **`mailshot-advert/SKILL.md`** — Powerplay supplies the advert artwork
   (JPEG/PNG < 200 KB). Asset stored in `_Assets!advert_base64` cell or
   OneDrive folder TBD.

4. **`COMPANY.md`** — success metric and threshold (currently placeholder).

5. **`reply-classification/SKILL.md`** — confirmation of where Mimecast
   delivers quarantine digest (Inbox vs dedicated folder).

6. **Excel tracker** — template `.xlsx` to be created with the named
   tables. Path stored at `docs/template-tracker.xlsx` (not in this
   package yet).

Until these are confirmed, the package can be imported and the agents
will work with the placeholder content. Calibration drafts will surface
the gaps quickly.

---

## Costs to expect

| Item | Monthly | Annual at pilot scale |
|---|---|---|
| Anthropic API (4 agents, low volume) | $50-100 | $600-1200 |
| Hunter.io Growth | $149 | $1,788 |
| Paperclip platform support (Agentic Engineering) | £499 | £5,988 |
| Strategy Day | — | £1,500 one-off |
| Workforce Build | — | £15,000 one-off |

Anthropic and Hunter billed to Powerplay direct (BYOK). Agentic
Engineering invoices the £499/mo and one-offs.

---

## Project-of-origin note

This package was built in conversation with Jon Miles. Configuration
work typically lives in the **Outbound Pipeline** Claude Project per
Agentic Engineering's project conventions; this package was assembled
in a customer-build conversation by explicit instruction. Before
committing to a Git repo, decide whether it belongs in:

- A new Powerplay-specific deployment repo (recommended for customer
  isolation).
- The Outbound Pipeline product repo as a customer instance under
  `customers/powerplay-newbiz/`.

The choice affects how shared improvements to skills (e.g.
`outreach-writing`, `reply-classification`) propagate across other
customer deployments.

---

## What this package is NOT

- It is not a finished pilot. Strategy Day fills the gaps.
- It is not a CRM. Excel is the system of record by design.
- It is not a sender. LMiles sends. Drafts only.
- It is not GDPR legal advice. The lawful basis position needs Powerplay
  legal sign-off at Strategy Day.
- It is not deployable without the Strategy Day inputs. Half the
  `powerplay-context` skill is placeholder until then.

---

## Contact

Jon Miles — Agentic Engineering Ltd — agentic-engineering.io
