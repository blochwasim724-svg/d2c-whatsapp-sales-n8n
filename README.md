# D2C WhatsApp Sales System (n8n + CRM)

Complete D2C WhatsApp sales automation built for n8n + Google Sheets + Razorpay + Gmail + Google Calendar.

## Security Notice
- **All 12 n8n workflows are exported INACTIVE.**
- **Zero API keys, tokens, passwords, emails, or phone numbers are hardcoded.** All auth uses n8n credentials (UI-only).

## Structure
- [`crm.html`](./crm.html) — Single-file mobile-friendly CRM dashboard (vanilla HTML/CSS/JS, Demo Mode + n8n Webhook login).
- [`n8n-workflows/`](./n8n-workflows/) — All 12 exported n8n workflow JSONs, plus:
  - [`n8n-workflows/all-workflows-compact.json`](./n8n-workflows/all-workflows-compact.json) — Single minified bundle of all 12 workflows, Data Table IDs, and Google Sheet schema (recommended for uploading to Claude AI).
  - [`n8n-workflows/all-workflows-bundle.json`](./n8n-workflows/all-workflows-bundle.json) — Pretty-printed version of the same bundle.
  - [`n8n-workflows/README.md`](./n8n-workflows/README.md) — Workflow index, Data Table IDs, and required n8n credential types.

## Workflows Included
1. `01-error-alert.json` — Central Error Trigger alert (WhatsApp + Gmail)
2. `02a-calculate-total.json` — Authoritative price calculator (`[{product_id, qty}]` only)
3. `02b-save-order.json` — Order validation (10-digit phone, 6-digit pincode, unique `order_id`) + Pending save
4. `02c-send-product-photo.json` — WhatsApp product photo sender
5. `02d-handoff-to-human.json` — Pause bot + owner alert
6. `03a-create-payment-link.json` — Razorpay Payment Link from `Orders.total` (paise, 2h expiry)
7. `03b-razorpay-webhook.json` — Signature verify, dedup, Paid/Failed updates, templates + 1h `payment_pending` reminder
8. `04-sales-agent-whatsapp.json` — Main WhatsApp AI Agent + Simple Memory (`phone`) + 5 tool sub-workflows
9. `05-order-tracking-notifier.json` — Orders `tracking_id` watcher → `order_shipped` template
10. `06-daily-owner-report.json` — Daily 9:00 AM IST Gmail report
11. `07-calendar-followups.json` — Shipped delivery follow-up & Handoff callback Calendar events
12. `08-crm-api.json` — 5 `headerAuth` (`x-crm-token`) CRM API webhooks + CORS + 400/500 errors
