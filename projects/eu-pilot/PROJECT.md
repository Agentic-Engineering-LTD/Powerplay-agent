---
name: EU Pilot
slug: eu-pilot
description: >
  3-month pilot project. Targets the Dan-curated seed list of 30-50 EU
  supermarket retailers (200-1000 store profile). All buyer research,
  outreach drafting, account briefs, and reply tracking happens here.
color: "#2C7BE5"
status: in_progress
targetDate: 2026-08-15
linkedGoals: []

# Budget envelope — see .paperclip.yaml
budget:
  scope: project
  windowKind: lifetime
  amountCents: 60000
  warnPercent: 80
  hardStopEnabled: true

# Execution workspace is not needed — agents do not write code or files
# requiring git worktrees. The Excel workbook on OneDrive is the work surface.
executionWorkspace:
  enabled: false
---

# EU Pilot — Project Overview

## Purpose

The single project for the pilot. Every issue, dossier, draft, and reply
classification rolls up here. At week 12 we run a project-level review to
decide: scale, adjust, or walk away.

## What lives in this project

- **Buyer research issues** — one per (retailer, role) pair from the seed list.
  Output: a row in the Excel tracker with the dossier filled in.
- **Outreach issues** — one per buyer profile that has reached "approved" state.
  Output: drafts in LMiles' Outlook Drafts folder, mirrored into the tracker.
- **One-pager issues** — for the top-10 priority retailers, the Outreach Writer
  produces a one-page account brief.
- **Reply review issues** — opened by the Chief of Staff when a reply needs
  human judgement (positive lead, "wrong person", policy question).
- **Weekly digest issues** — opened by the Chief of Staff on Monday mornings,
  closed when the digest email has been drafted and sent to LMiles.

## What does NOT live in this project

- Company-level strategy (lives at company level, approved by the board).
- Future-country expansion work (out of scope until pilot review).
- CRM integration work (out of scope for pilot).

## Key files outside Paperclip

- **Excel tracker**: `PowerplayTracker.xlsx` on LMiles' OneDrive. System of record.
  - Sheet `Seed` — Dan-curated retailer + role seed list.
  - Sheet `Buyers` — one row per (retailer, role) with dossier data.
  - Sheet `Outreach` — one row per email draft + send + reply state.
  - Sheet `Weekly` — Monday digest archive.
  - Sheet `_AgentState` — agents' own state columns. Humans should not edit.

- **LMiles' Outlook mailbox**:
  - Folder `Pilot/NeedsReview` — drafts waiting for Dan's QA.
  - Folder `Pilot/ReadyToSend` — drafts approved, awaiting LMiles' send.
  - Folder `Pilot/Sent` — sent items (Outlook moves automatically).
  - Folder `Pilot/Replies` — categorised inbound replies.

## Pilot phases

- **Week 0** — Strategy Day, Azure AD setup, Hunter.io account, seed list.
- **Week 1** — Build, integration tests, 5-10 manual calibration drafts.
- **Week 2** — Soft launch, first real sends, paced and watched.
- **Week 3** — First full Monday digest. Pilot in normal rhythm.
- **Week 7** — Mid-pilot review.
- **Week 12** — Pilot review against success metrics. Scale / adjust / walk away.

## Success criteria

To be locked at Strategy Day. Candidates: reply rate (target 5-10% on
hand-curated seed), meetings booked, pipeline created, cycle time.
