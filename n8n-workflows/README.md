# D2C WhatsApp Sales System — n8n Workflow Exports

All 12 workflows exported as **INACTIVE** n8n workflow JSONs with **zero hardcoded secrets/tokens/keys/emails/phones**.

## Files
- `01-error-alert.json` (`RXBr5bwMF2OMDNty`) — Error Trigger → Config → WhatsApp + Gmail alert
- `02a-calculate-total.json` (`1Ovj5CTEQm46t11j`) — Authoritative calculator (`[{product_id, qty}]` only, reads Products & Config)
- `02b-save-order.json` (`0R9jjXBV3ZMyYyKe`) — Validates 10-digit phone, 6-digit pincode, unique `order_id`, calls Calculate Total, saves `Pending`
- `02c-send-product-photo.json` (`66GT9tw7QnbAI50W`) — Sends product photo via WhatsApp Business Cloud API
- `02d-handoff-to-human.json` (`F4VaFkDQ7y2ewegF`) — Sets `Customers.bot_paused=TRUE`, appends tag/note, alerts owner
- `03a-create-payment-link.json` (`3ypbAOiyrzx8LlXm`) — Razorpay Payment Links API (`httpBasicAuth`), `Orders.total` in paise, 2h expiry
- `03b-razorpay-webhook.json` (`eWYq930X10wZ27sb`) — HMAC verify, dedup, `Paid`/`Failed`, Customers update, `order_confirmed`/`payment_failed`, 1h `payment_pending` reminder
- `04-sales-agent-whatsapp.json` (`schtZocvLJuQxy9z`) — Main WhatsApp AI Agent + Simple Memory (`phone10`) + 5 tool sub-workflows
- `05-order-tracking-notifier.json` (`0t6HQanZpmTizGjg`) — Watches Orders `tracking_id`, sends `order_shipped`, sets `Shipped` + `shipped_notified=yes`
- `06-daily-owner-report.json` (`8q9ChkXEFaIC82O5`) — Daily 9 AM IST Gmail report
- `07-calendar-followups.json` (`qVCB3oQEY0BkBXpK`) — Delivery follow-up & handoff callback Google Calendar events
- `08-crm-api.json` (`yfypnTaVAeDUwYJb`) — 5 `headerAuth` (`x-crm-token`) CRM webhook endpoints + CORS + 400/500 errors
- `all-workflows-bundle.json` — All 12 workflows (pretty-printed) + Data Table IDs + Sheet schema
- `all-workflows-compact.json` — Same bundle, minified (best for uploading/pasting to Claude AI)

## Built-in n8n Data Tables
- `processed_whatsapp_messages`: `PiLrQuSiARR0JL3W`
- `processed_razorpay_events`: `rDfI9UCRaI9suNVV`
- `payment_reminders_sent`: `l5Nqi1j0cN1JSrQI`
- `calendar_events_created`: `elgycgsVLPlJVWVp`

## Required n8n Credentials (UI-only)
- `googleSheetsOAuth2Api`, `googleSheetsTriggerOAuth2Api`, `whatsAppApi`, `whatsAppTriggerApi`, `gmailOAuth2`, `googleCalendarOAuth2Api`, `httpBasicAuth` (Razorpay), `crypto` (Razorpay webhook HMAC secret), `httpHeaderAuth` (`x-crm-token` for CRM API), `openAiApi` (or swap to Gemini/Anthropic)
