---
name: outlook-drafts
description: >
  Use when creating, updating, or moving a draft email in LMiles' Outlook
  mailbox via Microsoft Graph. Use for category management, extended
  properties (buyer-row linkage), and HTML-vs-plain-text body handling.
  Don't use for sending — you have no Mail.Send permission, by design.
metadata:
  paperclipSkillKey: powerplay/skills/outlook-drafts
---

# Outlook Drafts

How to write, update, and manage drafts in `LMiles@powerplaybrands.com`
via Microsoft Graph. Drafts only — sending is human, always.

## Permissions

Your Graph client has:
- `Mail.ReadWrite` on the LMiles mailbox (Drafts folder scope).
- `Mail.Read` on the same mailbox (Inbox, for Chief of Staff reply detection).

You do NOT have:
- `Mail.Send` — by design. The Graph API will reject any send attempt
  with `ErrorAccessDenied`.

If you ever find yourself reaching for `/sendMail` or `messages/{id}/send`,
stop. Those endpoints are not available to this agent system.

## Create a draft

```
POST https://graph.microsoft.com/v1.0/users/{LMILES_MAILBOX}/messages
Authorization: Bearer {accessToken}
Content-Type: application/json

{
  "subject": "AW26 licensed apparel — Carrefour Italia",
  "body": {
    "contentType": "Text",
    "content": "Hi Ana,\n\n[email body]\n\nBest,\nLMiles"
  },
  "toRecipients": [
    { "emailAddress": { "address": "ana.lopez@carrefour.fr", "name": "Ana Lopez" }}
  ],
  "categories": ["Pilot/NeedsReview"],
  "singleValueExtendedProperties": [
    {
      "id": "String {00020386-0000-0000-C000-000000000046} Name PaperclipBuyerRow",
      "value": "42"
    },
    {
      "id": "String {00020386-0000-0000-C000-000000000046} Name PaperclipTouch",
      "value": "1"
    }
  ]
}
```

Response includes the message `id` — store it on the Outreach row as
`touch_1_message_id` for the Chief of Staff to find replies later.

### `contentType`: when to use which

- **`Text`** — Touch 1 (always). Touch 3 (always). Default.
- **`HTML`** — Touch 2 if including the mailshot advert. See
  `mailshot-advert` skill for the inline image pattern.

### `from` field — typically omit

For delegated permissions on a user mailbox, the `from` address is
implied as the mailbox owner. Setting `from` explicitly can trigger
`ErrorRequestNotSupported` on some tenant configurations. Leave it
out unless your tenant specifically requires it.

### `toRecipients`

- Always include `emailAddress.address`.
- Including `emailAddress.name` is optional but renders nicely in
  Outlook ("Ana Lopez <ana.lopez@carrefour.fr>" rather than just the
  email).
- Single recipient per pilot email. No CC, no BCC by default. If
  Powerplay later wants CC on selected sends, that's a Strategy Day
  decision.

## Update an existing draft

After Dan requests changes, you revise:

```
PATCH https://graph.microsoft.com/v1.0/users/{LMILES_MAILBOX}/messages/{messageId}
Authorization: Bearer {accessToken}
Content-Type: application/json

{
  "subject": "Updated subject",
  "body": { "contentType": "Text", "content": "Updated body" }
}
```

The message `id` stays the same — useful: Outlook view doesn't lose its
place, threading remains coherent.

## Categories (the workflow signals)

Outlook categories are coloured labels that appear in the message list.
We use them as the workflow state for drafts:

| Category | Meaning | Set by |
|---|---|---|
| `Pilot/NeedsReview` | New draft awaiting Dan | Outreach Writer |
| `Pilot/ReadyToSend` | Dan approved, awaiting LMiles | Outreach Writer (after approval) |
| `Pilot/Sent` | LMiles sent | Outlook (automatically, when Sent Items) |
| `Pilot/Replies` | Reply received, classified | Chief of Staff |
| `Pilot/DigestPending` | Weekly digest awaiting CEO sign-off | Chief of Staff |
| `Pilot/DigestReady` | Digest approved, awaiting send | Chief of Staff (after CEO approval) |

### Set or change a category

```
PATCH .../messages/{messageId}
{ "categories": ["Pilot/ReadyToSend"] }
```

Categories are global per mailbox; LMiles' Outlook needs them created
once at Strategy Day:

1. Outlook → View → Categories → "All Categories" → "New"
2. Create the six listed above with distinct colours.
3. Recommended colours:
   - `Pilot/NeedsReview` — orange (attention needed)
   - `Pilot/ReadyToSend` — green (go)
   - `Pilot/Sent` — grey (archived state)
   - `Pilot/Replies` — purple (action context)
   - `Pilot/DigestPending` — yellow (review wait)
   - `Pilot/DigestReady` — green (go)

### Outlook rules

LMiles can configure Outlook rules to filter the categories into virtual
folders or smart-folder views — recommended for daily scanning. The
rules are configured client-side at Strategy Day, not via Graph.

## Single-value extended properties

Categories are visible to humans; extended properties are hidden metadata.
We use them to link drafts back to the Excel `Outreach` row.

### The pattern

```
"singleValueExtendedProperties": [
  {
    "id": "String {00020386-0000-0000-C000-000000000046} Name PaperclipBuyerRow",
    "value": "42"
  }
]
```

Breakdown:
- `String` — the data type.
- `{00020386-0000-0000-C000-000000000046}` — the standard "Public Strings"
  property set GUID. Use this exact value.
- `Name PaperclipBuyerRow` — the property name (your custom name).
- `value` — the value (the Excel row number, as a string).

### Properties we use

| Property | Purpose |
|---|---|
| `PaperclipBuyerRow` | Excel `Outreach` row number this draft maps to |
| `PaperclipTouch` | `1`, `2`, or `3` |
| `PaperclipAgentId` | Agent that drafted (audit) |
| `PaperclipRunId` | Run ID that drafted (audit) |

### Reading extended properties

When the Chief of Staff finds a reply in the Inbox, they query the
original message thread by `conversationId`, then read its extended
properties to find the buyer row:

```
GET .../messages/{messageId}
  ?$select=id,subject,from,conversationId
  &$expand=singleValueExtendedProperties($filter=id eq 'String {00020386-0000-0000-C000-000000000046} Name PaperclipBuyerRow')
```

This lets reply detection work even when the buyer replies in a slightly
different form than the To: address.

## Saving without sending

Important detail: a `POST /messages` creates a **draft** by default. It
doesn't send. The message lives in the Drafts folder until LMiles opens
it and clicks Send.

What this means in practice:
- You never call `/send`. The Drafts-folder behaviour is the design.
- Graph doesn't have a "queue for later" send — drafts stay drafts until
  manual send.
- Outlook Online and Outlook Desktop both show the draft immediately
  after the Graph response returns 201. No sync delay.

## Folder vs Drafts vs Sent Items

Drafts live in `/me/mailFolders/drafts/messages`. After LMiles sends, the
message moves to `/me/mailFolders/sentitems/messages`. The Chief of Staff
reads Sent Items to confirm which drafts have actually been sent (and
when).

```
GET /users/{mailbox}/mailFolders/sentitems/messages
  ?$filter=categories/any(c:c eq 'Pilot/Sent')
  &$select=id,subject,toRecipients,sentDateTime,internetMessageId
```

The `internetMessageId` is the global message ID used in `In-Reply-To`
and `References` headers of any reply — this is how the Chief of Staff
matches inbound replies to outbound sends.

## Limits and gotchas

- **Message size**: 4 MB hard limit on Graph message API. With inline
  advert images < 200 KB and short text bodies, plenty of headroom.
- **Attachments**: 4 attachments per message via the inline POST. For
  more, use the `/attachments` sub-endpoint after the initial create.
  Pilot won't hit this.
- **Rate limits**: Graph's standard limit is generous for low-volume
  drafting (well under 1000 calls/hour). Don't worry about it at pilot
  scale.
- **Throttling on Sent Items reads**: high-frequency polling of the Sent
  Items folder can trigger throttling. The Chief of Staff polls every
  ~2.5 hours (cron `0 11,16 * * 1-5`) — fine.
- **Tenant policies**: some Mimecast or Exchange policies modify
  outbound headers after Graph hands off. Don't rely on exact-match
  header preservation between draft and sent versions.

## Discipline

- **Never call `/send` or `/sendMail`.** Not in code, not in retries.
  Drafts only.
- **Set the extended property on every draft.** Reply detection depends
  on it.
- **Set the category on every draft.** Workflow depends on it.
- **Don't include API keys, refresh tokens, or other secrets in any
  draft body, subject, or extended property.** The mailbox is sharable.
- **Don't draft to test addresses.** Don't draft to your own throwaway
  Gmail to "see if it works." Production mailbox, real recipients,
  real Drafts folder.
