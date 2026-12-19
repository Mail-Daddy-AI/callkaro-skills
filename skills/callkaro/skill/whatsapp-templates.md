# WhatsApp Message Templates
<!-- graph-summary: Create, list, edit and delete WhatsApp message templates with ck whatsapp templates / template-create / template-edit / template-delete or the MCP tools. A JSON spec is checked deterministically first (dry run), then saved to Meta; status is checked later. Covers the spec format, variables and examples, buttons, click tracking, limits and common rejections. -->

Templates live in the account's Meta WhatsApp Business Account. Creating one **submits it to Meta for review**
(status `PENDING`; later `APPROVED` or `REJECTED`). The CLI/MCP don't wait: list templates later to see the outcome.

## Commands

```bash
ck whatsapp templates [--status APPROVED|PENDING|REJECTED] [--json]
ck whatsapp template-create order_update.json --dry-run        # checks only, sends nothing
ck whatsapp template-create order_update.json                  # checks, then saves to Meta
ck whatsapp template-create promo.json --header-file ./banner.png   # IMAGE/VIDEO/DOCUMENT header
ck whatsapp template-edit <templateId> changes.json [--dry-run] [--name <n>] [--yes]
ck whatsapp template-delete <templateId> --name <templateName> [--yes]
```

`template-create` always runs the deterministic checks first and only a clean spec is sent. Every problem is listed at
once (with the field it is about), so fix them all and run again. `--dry-run` stops after the checks.

## The spec

```json
{
  "name": "order_update",
  "category": "UTILITY",
  "language": "en_US",
  "header": { "type": "TEXT", "text": "Order {{1}} update", "example": "A123" },
  "body": { "text": "Hi {{1}}, your order {{2}} ships today.", "examples": ["Asha", "A123"] },
  "footer": "Thanks for shopping",
  "buttons": [
    { "type": "QUICK_REPLY", "text": "Stop" },
    { "type": "URL", "text": "Track order", "trackClicks": true, "destination": "https://shop.example.com/o/{{1}}" },
    { "type": "PHONE_NUMBER", "text": "Call us", "phone_number": "+919876543210" }
  ]
}
```

- **name**: lowercase letters, numbers, underscores (`order_update`). Fixed once created. **language**: `en_US` (default) or `en`.
- **category**: `UTILITY` or `MARKETING`. Meta may recategorise a template it thinks is marketing.
- **body** (required, ≤1024 chars): variables are `{{1}}`, `{{2}}`… with no gaps. Give an example for **every** variable, as an
  array in variable order or an object `{"1": "Asha"}`.
- **header** (optional): `TEXT` (≤60 chars, at most one variable `{{1}}`, not at the start or end, needs `example`), or
  `IMAGE`/`VIDEO`/`DOCUMENT` with a sample-media handle (the CLI makes it from `--header-file`; MCP can't upload files).
- **footer** (optional, ≤60 chars, no variables).
- **buttons** (≤10; ≤2 URL, ≤1 phone; keep quick replies together; text ≤25 chars):
  - `QUICK_REPLY`: `text`.
  - `URL` static: a full `url`. Dynamic: one `{{1}}` in `url` plus an `example` full URL.
  - `URL` with **click tracking**: `"trackClicks": true` and the real `destination` (may contain one `{{1}}`). The template's button
    points at the CallKaro redirect, and clicks show in `ck whatsapp template-clicks`.
  - `PHONE_NUMBER`: `phone_number` with country code.

## Catalog and carousel templates
Both are `MARKETING` only (the default when `type` is set) and have no `header`.

- **`"type": "CATALOG"`**: `body` and optional `footer`; leave `buttons` out, the one "View catalog" button is added. It opens the
  business's product catalog, which must be connected to the WhatsApp Business account in Meta Commerce Manager. When sending,
  the optional `CATALOG::THUMBNAIL` variable (campaign CSV column `catalog_thumbnail`) picks the product shown as the thumbnail.
- **`"type": "CAROUSEL"`**: `body` plus `cards` (2-10); no `footer` or top-level `buttons`. Every card has the same shape:
  ```json
  { "header": { "type": "IMAGE", "file": "./card1.jpg" },
    "body": { "text": "Model {{1}}", "examples": ["Swift"] },
    "buttons": [{ "type": "QUICK_REPLY", "text": "Interested" }, { "type": "URL", "text": "Buy", "url": "https://x.com/{{1}}", "example": "https://x.com/swift" }] }
  ```
  `header.type` is `IMAGE` or `VIDEO` on every card; the CLI uploads `file`, otherwise give a `handle`. The card body is optional
  (≤160 chars) but on all cards or none; 1 or 2 buttons (Meta rejects a card with none) with the same types in the same order on every card; no click tracking.
  When sending, every card needs its media: mapping keys `CARD[0]::HEADER::MEDIA`, `CARD[0]::BODY::{{1}}`,
  `CARD[0]::BUTTON_URL[1]::{{1}}`; campaign CSV columns `card_0_body_1`, `card_0_button_1_1`, with the card images entered once
  on the campaign form. A carousel cannot be a campaign's follow-up message.

## Rules of thumb
- Don't put a variable at the very start or end of a text line, and don't use a line that is only variables.
- Use realistic example values; Meta rejects templates whose examples look like placeholders.
- Utility templates must be about a transaction the customer made; promotional content belongs in `MARKETING`.
- Editing sends an approved template back to review and Meta limits edits; prefer creating a new template.
  (The dashboard has template editing switched off for the same reason.) Deleting is permanent and Meta blocks reusing the name for a while.

## MCP
`list_whatsapp_templates`, `create_whatsapp_template` (`template`, optional `dryRun`), `edit_whatsapp_template` and
`delete_whatsapp_template` (both ask for confirmation). The same checks run first.
