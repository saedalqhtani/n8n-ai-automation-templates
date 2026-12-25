# n8n AI Automation Templates

Free, production-minded **n8n** workflow templates for **lead qualification** and **Cal.com booking alerts**. Zero hardcoded secrets — credentials and destination URLs use `$env` variables so you can import and run without editing secrets into the JSON.

---

## Two Free Starter Workflows

| File | Nodes | What It Does | Requirements |
|---|---:|---|---|
| [`free-starter/webhook-to-openai-lead-scorer.json`](free-starter/webhook-to-openai-lead-scorer.json) | 5 | Receives inbound form/webhook leads, normalizes fields, scores 0–100 with OpenAI JSON mode (`hot` / `warm` / `cold`), and returns structured routing JSON | n8n (Cloud or Self-Hosted) + `OPENAI_API_KEY` |
| [`free-starter/calcom-booking-webhook-notifier.json`](free-starter/calcom-booking-webhook-notifier.json) | 5 | Receives a Cal.com booking webhook, normalizes the guest and slot, formats a readable summary, forwards a confirmation/alert payload, and responds to Cal.com | n8n + `BOOKING_ALERT_WEBHOOK_URL` |

### 1) Lead scorer

```mermaid
flowchart LR
    A[Incoming Lead Webhook<br/>POST /masar-lead-scorer] --> B[Validate & Normalize Lead<br/>Code Node]
    B --> C[OpenAI Lead Scorer<br/>JSON Mode 0-100]
    C --> D[Parse Score & Route<br/>hot / warm / cold]
    D --> E[Respond to Webhook<br/>Structured JSON]
```

### 2) Cal.com booking notifier

```mermaid
flowchart LR
    A[Cal.com Booking Webhook<br/>POST /masar-calcom-booking] --> B[Normalize Guest & Slot]
    B --> C[Format Summary]
    C --> D[Send Confirmation/Alert Webhook<br/>BOOKING_ALERT_WEBHOOK_URL]
    D --> E[Respond to Webhook]
```

The booking starter accepts the usual Cal.com envelope (`triggerEvent` + `payload.attendees`, `startTime`, `endTime`) and also a flatter test payload. It does not call Cal.com's API and does not store a Cal.com API key.

---

## 3-Minute Quick Start

1. **Import a JSON file into n8n:**
   - Open your n8n workspace -> **Workflows** -> **Add Workflow** -> top-right menu (**...**) -> **Import from File**.
   - Select one of the two files in `free-starter/`.
2. **Set environment variables (zero hardcoded secrets):**
   - `OPENAI_API_KEY` — required only for the lead scorer
   - `OPENAI_MODEL` *(optional)* — defaults to `gpt-4o-mini`
   - `BOOKING_ALERT_WEBHOOK_URL` — required only for the booking notifier; any HTTPS endpoint that accepts a JSON POST (Slack incoming webhook, Telegram bot relay, Make, or another n8n webhook)
3. **Test the lead scorer:**

```bash
curl -X POST https://YOUR-N8N-HOST/webhook-test/masar-lead-scorer \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Alex Rivera",
    "email": "alex@northstar-ops.com",
    "company": "Northstar Ops",
    "budget": "$3,000",
    "message": "We need automated lead qualification and HubSpot sync for 400 inbound leads/month."
  }'
```

4. **Test the Cal.com booking notifier:**

```bash
curl -X POST https://YOUR-N8N-HOST/webhook-test/masar-calcom-booking \
  -H "Content-Type: application/json" \
  -d '{
    "triggerEvent": "BOOKING_CREATED",
    "payload": {
      "title": "Intro call",
      "uid": "bk_123",
      "startTime": "2026-12-26T10:00:00Z",
      "endTime": "2026-12-26T10:30:00Z",
      "location": "https://meet.example.com/abc",
      "attendees": [
        { "name": "Noura Ali", "email": "noura@example.com", "timeZone": "Asia/Riyadh" }
      ]
    }
  }'
```

In Cal.com, point the booking webhook (`BOOKING_CREATED`) at your production n8n URL for path `masar-calcom-booking` after you activate the workflow.

---

## Need the Full 3-Workflow Production Pack? (32 Nodes — $19 Instant Download)

If you want the complete, client-ready automation suite beyond these two free 5-node starters, grab the **Masar n8n AI Blueprints Pack** — 3 full production workflows (`32` nodes total) + bilingual Arabic/English setup & handoff guide. Checkout is live on Gumroad, with instant download after payment.

1. **AI Lead Qualification + HubSpot CRM Sync (`10` nodes):** AI scoring (0–100), HubSpot contact & deal upsert, instant hot-lead sales alerts, and automated nurture routing.
2. **AI Appointment Booking + Cal.com Follow-Up (`14` nodes):** AI intent & slot extraction, Cal.com v2 booking, 24h & 1h reminders, and no-show reschedule flow.
3. **AI Support Email Triage & Escalation (`8` nodes):** Grounded FAQ auto-replies with confidence gating (`>= 0.85`), human escalation alerts, and helpdesk ticket logging.

- **Get the Full Pack (English — $19):** https://saeedalqhtani.gumroad.com/l/masar-n8n-blueprints?utm_source=github&utm_medium=readme
- **احصل على الحزمة الكاملة (العربية — $19):** https://saeedalqhtani.gumroad.com/l/masar-n8n-blueprints?utm_source=github&utm_medium=readme

---

## Done-For-You AI Automation & 24/7 AI Chatbots

Prefer a custom deployment tailored to your CRM, calendar, website, or WhatsApp? **Masar Automation** designs, builds, and maintains production AI workflows and 24/7 Website/WhatsApp AI chatbots for B2B teams.

- **Agency Website (English):** https://masar-automation.pages.dev/en/
- **موقع الوكالة (العربية):** https://masar-automation.pages.dev/

---

## العربية — قالبان مجانيان لـ n8n

يحتوي هذا المستودع على قالبين مجانيين جاهزين للاستيراد:

1. `free-starter/webhook-to-openai-lead-scorer.json` — 5 عقد: يستقبل بيانات العملاء عبر Webhook ويقيّمهم من 0 إلى 100 باستخدام `OPENAI_API_KEY`.
2. `free-starter/calcom-booking-webhook-notifier.json` — 5 عقد: يستقبل حجز Cal.com، يرتّب بيانات الضيف والموعد، يجهّز ملخصاً، ويرسل تنبيهاً إلى `BOOKING_ALERT_WEBHOOK_URL` ثم يرد على الـ Webhook.

لا توجد مفاتيح ثابتة داخل الملفات.

- **للحزمة الإنتاجية الكاملة (3 قوالب، 32 عقدة — $19 تحميل فوري عبر Gumroad):** https://saeedalqhtani.gumroad.com/l/masar-n8n-blueprints?utm_source=github&utm_medium=readme
- **English pack page:** https://saeedalqhtani.gumroad.com/l/masar-n8n-blueprints?utm_source=github&utm_medium=readme
- **لخدمات الأتمتة المخصصة وبناء شات بوت ذكي 24/7 للموقع وواتساب:** https://masar-automation.pages.dev/

---

## License

MIT License — see [`LICENSE`](LICENSE) for details.
