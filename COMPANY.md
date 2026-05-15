---
name: Powerplay New Business (EU Pilot)
slug: powerplay-newbiz
description: >
  AI agent workforce for Powerplay Brands Ltd, running a 3-month pilot to test
  cold outbound as a viable channel for mid-tier EU grocery accounts across
  Powerplay's licensed apparel portfolio (Reebok, Timberland, DKNY, Lee, Wrangler).
brandColor: "#1F3A93"
goal: |
  Over a 3-month pilot, test whether systematic cold outbound to a Dan-curated
  seed list of 30-50 mid-tier EU supermarket retailers (200-1000 stores) can
  generate qualified buyer conversations for Powerplay's licensed apparel range.

  Definition of "qualified conversation" and the success threshold to be locked
  at Strategy Day. Until then, treat reply rate (target 5-10% on hand-curated
  seed) and meetings-booked as the leading indicators.

  Constraints:
  - Every email is human-reviewed by Dan and human-sent by LMiles. No auto-send.
  - Every dossier claim must cite a source URL or be marked as assumption.
  - Hunter.io confidence threshold for emails: >= 80.
  - First-touch emails are plain text. Mailshot advert goes in touch 2 or 3 only.
  - Operate within Powerplay's Mimecast / M365 governance — IT in the loop.

approvalsRequired:
  - strategy
  - hire_agent
  - budget_override

hiringApproval:
  requireBoardApproval: true
---

# Powerplay New Business — EU Pilot

This Paperclip company is a digital new-business desk for Powerplay Brands Ltd.
Four AI workers — a CEO and three reports — research mid-tier EU grocery
retailers, identify the right buyers, draft tailored outreach, and report
weekly to the executive sponsor.

## The board

- **Exec sponsor / sending face**: L. Miles (`LMiles@powerplaybrands.com`)
- **Operating manager** (reviews drafts, curates the seed list): Dan
- **Build / platform owner**: Agentic Engineering Ltd (Jon Miles)

## What this company does

1. **Maps mid-tier EU supermarket retailers** matching the 200-1000 store profile
   — but only across the human-curated seed list during pilot. Full EU mapping
   is a v2 question.

2. **Identifies named buyers** at each target retailer for apparel, underwear,
   socks, basics, towels, and swimwear categories — across menswear, ladieswear,
   and kidswear.

3. **Verifies buyer email addresses** via Hunter.io (Growth tier) with a >=80
   confidence threshold. No email used below that.

4. **Drafts personalised outreach**: an intro plus two follow-ups, tailored by
   country, retailer type, and buyer role.

5. **Produces one-page account briefs** for the top 10 priority retailers.

6. **Maintains the Excel tracker** as the system of record. State columns,
   timestamps, dossier rows, draft mirrors.

7. **Watches the LMiles inbox** for replies. Classifies them. Updates the
   tracker. Surfaces what needs human attention.

8. **Reports weekly** to LMiles every Monday at 08:00 Europe/London: what was
   drafted, what was sent, what came back, what to focus on this week.

## How this company is governed

- **Strategy approval**: required before any work begins. The CEO agent submits
  the proposed week's plan; the board approves before delegation.
- **Hire approval**: required for any new agent the CEO wants to add.
- **Budget approval**: required for any cap increase above the configured limit.
- **Execution policy on outreach**: every email draft routes through a review
  stage (Dan) before reaching LMiles' Outlook Drafts folder for send.
- **Comment-required runtime invariant**: every agent run must leave a comment
  on the issue it touched. No silent completions.

## What this company does NOT do

- It does not send emails. LMiles sends, from his own mailbox, every time.
- It does not create accounts on behalf of anyone.
- It does not bypass Mimecast — sends pass through normal corporate filtering.
- It does not fabricate. Every dossier claim has a source URL or an explicit
  "assumption" flag.
- It does not store personal data outside the Powerplay Microsoft 365 tenant
  (the Excel workbook on OneDrive, LMiles' inbox, the spreadsheet rows). Hunter.io
  caches are the only third-party processing in scope.

## Operating principles

- **Fix the process first, then build the digital team.** Strategy Day before
  build. Build before scale.
- **You're the board. The agents are the workforce.** Every consequential
  decision goes through a human.
- **No fabrication.** Sources or silence.
- **Cheap to test, cheap to walk away.** 3 months, defined success metric,
  portable data, 30-day exit.

---

*Operated by Agentic Engineering Ltd. Built on Paperclip.*
