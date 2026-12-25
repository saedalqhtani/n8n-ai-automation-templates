# n8n AI Automation Templates

Free, production-minded **n8n** AI workflow templates for **lead qualification, appointment booking, CRM sync, and support triage** (OpenAI + HubSpot + Cal.com). Zero hardcoded secrets — every template uses clean `$env` variables so you can import and run in minutes.

---

## Free Starter Workflow Included in This Repo

| File | Nodes | What It Does | Requirements |
|---|---:|---|---|
| [`free-starter/webhook-to-openai-lead-scorer.json`](free-starter/webhook-to-openai-lead-scorer.json) | 5 | Receives inbound form/webhook leads, normalizes fields, scores 0–100 with OpenAI JSON mode (`hot` / `warm` / `cold`), and returns structured routing JSON | n8n (Cloud or Self-Hosted) + `OPENAI_API_KEY` |

### Architecture

```mermaid
flowchart LR
    A[Incoming Lead Webhook<br/>POST /masar-lead-scorer] --> B[Validate & Normalize Lead<br/>Code Node]
    B --> C[OpenAI Lead Scorer<br/>JSON Mode 0-100]
    C --> D[Parse Score & Route<br/>hot / warm / cold]
    D --> E[Respond to Webhook<br/>Structured JSON]
```

---

## 3-Minute Quick Start

1. **Import the JSON into n8n:**
   - Open your n8n workspace -> **Workflows** -> **Add Workflow** -> top-right menu (**...**) -> **Import from File**.
   - Select `free-starter/webhook-to-openai-lead-scorer.json`.
2. **Set Environment Variables (Zero Hardcoded Secrets):**
   - `OPENAI_API_KEY` — your OpenAI API key
   - `OPENAI_MODEL` *(optional)* — defaults to `gpt-4o-mini`
3. **Test with `curl`:**
   Click **Test Workflow** in n8n and send a sample lead:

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

---

## Need the Full 3-Workflow Production Pack? (32 Nodes — $19 Instant Download)

If you want the complete, client-ready automation suite beyond the free 5-node starter, grab the **Masar n8n AI Blueprints Pack** — 3 full production workflows (`32` nodes total) + bilingual Arabic/English setup & handoff guide:

1. **AI Lead Qualification + HubSpot CRM Sync (`10` nodes):** AI scoring (0–100), HubSpot contact & deal upsert, instant hot-lead sales alerts, and automated nurture routing.
2. **AI Appointment Booking + Cal.com Follow-Up (`14` nodes):** AI intent & slot extraction, Cal.com v2 booking, 24h & 1h reminders, and no-show reschedule flow.
3. **AI Support Email Triage & Escalation (`8` nodes):** Grounded FAQ auto-replies with confidence gating (`>= 0.85`), human escalation alerts, and helpdesk ticket logging.

- **Get the Full Pack (English — $19):** https://masar-automation.pages.dev/en/pack/
- **احصل على الحزمة الكاملة (العربية — $19):** https://masar-automation.pages.dev/pack/

---

## Done-For-You AI Automation & 24/7 AI Chatbots

Prefer a custom deployment tailored to your CRM, calendar, website, or WhatsApp? **Masar Automation** designs, builds, and maintains production AI workflows and 24/7 Website/WhatsApp AI chatbots for B2B teams.

- **Agency Website (English):** https://masar-automation.pages.dev/en/
- **موقع الوكالة (العربية):** https://masar-automation.pages.dev/

---

## العربية — قالب n8n مجاني لتأهيل العملاء بالذكاء الاصطناعي

يحتوي هذا المستودع على قالب **n8n** مجاني وجاهز للاستيراد (`free-starter/webhook-to-openai-lead-scorer.json` — 5 عقد) يستقبل بيانات العملاء عبر Webhook، يقيّمهم بالذكاء الاصطناعي من 0 إلى 100 (`hot` / `warm` / `cold`) باستخدام متغير البيئة `OPENAI_API_KEY` بدون أي مفاتيح ثابتة.

- **للحزمة الإنتاجية الكاملة (3 قوالب، 32 عقدة: HubSpot + Cal.com + فرز الدعم الفني مع دليل تشغيل عربي/إنجليزي — $19 تحميل فوري):** https://masar-automation.pages.dev/pack/
- **لخدمات الأتمتة المخصصة وبناء شات بوت ذكي 24/7 للموقع وواتساب:** https://masar-automation.pages.dev/

---

## License

MIT License — see [`LICENSE`](LICENSE) for details.
