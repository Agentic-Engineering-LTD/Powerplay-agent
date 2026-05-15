---
name: mailshot-advert
description: >
  Use when Powerplay has supplied a mailshot advert image and you need to
  decide whether and how to include it in a Touch 2 or Touch 3 email.
  Don't use for Touch 1 — Touch 1 is plain text, no exceptions.
metadata:
  paperclipSkillKey: powerplay/skills/mailshot-advert
---

# Mailshot Advert Handling

The brief includes a "mailshot advert" as one of Powerplay's outreach
inputs. The advert is a single image (or set of images) showing the
licensed apparel range. This skill governs when and how it appears in
outbound — without breaking deliverability.

## The rule

**Touch 1 is plain text. No exceptions.**

The advert may appear in Touch 2 or Touch 3 — and only if:

1. Powerplay has supplied the actual advert artwork at Strategy Day.
2. The recipient hasn't bounced or unsubscribed.
3. The recipient hasn't replied to Touch 1 (a positive reply triggers a
   personal follow-up from LMiles, not a templated touch).
4. The image is a single inline JPEG or PNG, under 200 KB after compression.
5. The image dimensions are sensible for inline preview (max ~600px wide).

## Why Touch 1 is plain text

Deliverability. Mimecast and the receiving gateway's spam filters
disproportionately flag emails that:

- Contain inline images on first contact from a new sender to a corporate
  domain.
- Use HTML markup beyond the minimum.
- Carry tracking pixels or external font/script references.
- Have a high image-to-text ratio (a small text block above a big image
  is the classic newsletter spam pattern).

The cost of being filtered on Touch 1 is the entire conversation —
recipient never sees the email. Plain text reduces that risk to near zero.

Touch 2 is sent after Touch 1 has been delivered (or attempted), so the
sender-recipient pair already has one cleanly-classified message. The
gateway's tolerance for image content is higher.

## How to include the advert in Touch 2

Use Microsoft Graph's attachment-with-inline pattern. The image is
attached, then referenced inline via `cid:` in the body.

```
POST https://graph.microsoft.com/v1.0/users/{LMILES_MAILBOX}/messages
{
  "subject": "Re: AW26 licensed apparel — Carrefour Italia",
  "body": {
    "contentType": "HTML",
    "content": "
      <p>Hi Ana,</p>
      <p>Following up briefly on last week's note. The AW26 licensed apparel
      range is now visible across denim and basics — Lee and Wrangler
      together cover the women's-expansion category we discussed.</p>
      <p><img src='cid:advert-img-001' alt='Powerplay AW26 licensed apparel range' /></p>
      <p>Worth a 20-minute call if AW26 supplier planning is in view?</p>
      <p>Best,<br>LMiles</p>
    "
  },
  "toRecipients": [...],
  "categories": ["Pilot/NeedsReview"],
  "attachments": [
    {
      "@odata.type": "#microsoft.graph.fileAttachment",
      "name": "advert.jpg",
      "contentType": "image/jpeg",
      "isInline": true,
      "contentId": "advert-img-001",
      "contentBytes": "<base64-encoded image>"
    }
  ]
}
```

Critical points:

- **`contentType: "HTML"`** on the body — required for the inline `<img>`.
  Outlook renders cleanly; spam gateways still see image-with-text-context
  rather than pure HTML newsletter shape.
- **`isInline: true`** on the attachment — without it, the image shows as
  a downloadable file rather than inline.
- **`contentId`** matches the `cid:` in the body src.
- **No external image URLs.** Don't reference images on a CDN — that
  triggers tracking-pixel flags.
- **Sensible `alt` text** — both for accessibility and for filters that
  weight empty alt as a spam signal.

## How to include in Touch 3

Generally **don't**. Touch 3 is a quiet, plain-text close. Adding the
advert here looks pushy and undermines the "I'll stop here for now"
tone. If Powerplay specifically requests the advert in Touch 3 at Strategy
Day, follow the Touch 2 pattern but keep the text even shorter.

## Where the artwork comes from

At Strategy Day, Powerplay supplies:

1. The advert artwork (JPEG or PNG, compressed under 200 KB).
2. The asset stored somewhere accessible to the agent at run time. Options
   in order of preference:
   - **Excel hidden sheet** — `_Assets!advert_base64` cell holds the
     base64-encoded image. Simplest, no extra integration.
   - **OneDrive folder** — agent reads the image via Graph at draft time.
     Adds a Graph call.
   - **Local file in agent workspace** — copied in at deploy time. Brittle
     across hosts; not recommended.

Until Powerplay supplies artwork, **do not draft Touch 2 with an advert**.
Either:
- Send plain-text Touch 2 (recommended interim), or
- Wait on Touch 2 until artwork is delivered (only if Strategy Day decides
  the advert is mandatory).

The CEO decides which interim posture to use. Surface it via issue.

## Spam-score considerations

Even with the careful inline pattern above, a Touch 2 with an advert
scores slightly higher with most spam filters than a Touch 2 without.
Mitigations:

- Keep the text-to-image ratio at least 2:1 (more text than image area).
- The text references something specific about the recipient (no generic
  template). This signals "personal email" not "newsletter blast."
- Avoid trigger words in subject + body: "free," "discount," "offer,"
  "exclusive," "limited time," "click here," "act now."
- Don't link the image to anything. Pure inline preview.
- One image. Not a gallery, not a side-by-side, not a logo + product shot.

## Failure modes to watch

- **Recipient mail client renders the image as a download link** — happens
  on some text-mode Outlook clients and some mobile clients. Acceptable;
  the email is still readable.
- **Mimecast strips the inline attachment on send** — possible if
  Powerplay's outbound DLP policy is aggressive. Surface to IT at Strategy
  Day; if confirmed, drop the advert entirely from Touch 2 and rely on
  plain text.
- **Recipient gateway flags the image-bearing reply chain** — flags Touch 2
  but not Touch 1. If multiple recipients report no reply after Touch 2,
  the Chief of Staff should check whether Touch 2s are being delivered
  (look at conversation thread completeness in `Pilot/Sent`).

## Self-check before writing

- [ ] This is Touch 2 or Touch 3, not Touch 1.
- [ ] Advert artwork is supplied and current.
- [ ] Single inline image, < 200 KB, sensible dimensions.
- [ ] Text-to-image ratio ≥ 2:1.
- [ ] No promotional trigger words.
- [ ] `isInline: true` on the attachment.
- [ ] `cid:` reference matches `contentId`.
- [ ] Text references something specific about the recipient.
- [ ] No tracking pixels, no external resources.
