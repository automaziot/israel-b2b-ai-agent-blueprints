# Israel B2B AI Agent & ERP Automation Blueprints (n8n + MCP + WhatsApp + Voice)

**Built & maintained by [אוטומציות AI (Automaziot AI)](https://automaziot.ai)** — OpenAI Select Partner · Tel Aviv, Israel.

Open-source, production-shaped **n8n workflow blueprints & integration architectures** for Israeli mid-market and enterprise B2B systems: **Priority ERP (REST/OData)**, **Hashavshevet (H-Web / H-Connect)**, **Fireberry CRM**, **monday.com**, **Hebrew SIP Voice AI**, and **Israeli Privacy Law Amendment 13** data-minimization middleware.

> **100% generic reference architectures** — zero client data, zero hardcoded secrets, MIT licensed. Replace placeholder credentials with your own environment variables.

---

## Included Blueprints

| # | Blueprint | Systems Covered | Reference Guide & Interactive Tools |
|---|---|---|---|
| 01 | [`01-priority-odata-whatsapp-draft-agent`](./01-priority-odata-whatsapp-draft-agent/) | Priority ERP REST/OData (`ORDERS`, `CUSTOMERS`, BPM Webhooks) + Meta WhatsApp Business Cloud API + Human-Approval Draft Queue | [Priority + WhatsApp Guide](https://automaziot.ai/blog/priority-whatsapp) · [Priority API Guide](https://automaziot.ai/blog/priority-api) · [ERP Readiness Checker](https://automaziot.ai/tools/erp-ai-readiness) |
| 02 | [`02-hashavshevet-invoice-pdf-validator`](./02-hashavshevet-invoice-pdf-validator/) | Hashavshevet (`H-Web` WizCloud API / `H-Connect`) + Email PDF Intake + Israel Tax Authority ₪5,000 Allocation Number (`מספר הקצאה`) Check + Duplicate Guard | [Hashavshevet API Guide](https://automaziot.ai/blog/hashavshevet-api) · [ERP Readiness Checker](https://automaziot.ai/tools/erp-ai-readiness) |
| 03 | [`03-fireberry-whatsapp-ai-agent`](./03-fireberry-whatsapp-ai-agent/) | Fireberry CRM REST API (`tokenid`) + Official Meta WhatsApp Cloud API + 24-Hour Window Utility Template Fallback + Task Escalation | [Fireberry + WhatsApp AI Guide](https://automaziot.ai/blog/fireberry-whatsapp-ai) |
| 04 | [`04-monday-whatsapp-lead-sync`](./04-monday-whatsapp-lead-sync/) | monday.com GraphQL API + WhatsApp AI Lead Qualification + Calendar Booking & Rep Handoff | [monday.com + WhatsApp Guide](https://automaziot.ai/blog/monday-whatsapp) |
| 05 | [`05-hebrew-sip-voice-agent-handoff`](./05-hebrew-sip-voice-agent-handoff/) | Hebrew Voice AI (SIP Trunk Inbound/Outbound) + Real-Time Transcript Summary + CRM Ticket + Warm Rep Transfer | [AI Call Center Guide](https://automaziot.ai/blog/ai-call-center) · [Hebrew Voice Agent Service](https://automaziot.ai/services/voice-agent) |
| 06 | [`06-amendment-13-pii-minimization-middleware`](./06-amendment-13-pii-minimization-middleware/) | Israeli Privacy Protection Law Amendment 13 PII Masking (Israeli ID / Teudat Zehut, Credit Cards, Phones) + Audit Log Before LLM Calls | [Amendment 13 + AI Guide](https://automaziot.ai/blog/amendment-13-ai) · [Amendment 13 Readiness Checker](https://automaziot.ai/tools/amendment-13-ai-checker) |

---

## Free Interactive Planning Tools (Hebrew & English)

- **[AI Agent & Automation Cost / ROI Calculator (Setup & Own)](https://automaziot.ai/tools/ai-roi-calculator)** — Calculate transparent one-time Setup & Own cost vs. 24-month SaaS/retainer TCO.
- **[Israeli ERP/CRM AI Readiness Checker](https://automaziot.ai/tools/erp-ai-readiness)** — Check API layers, auth methods, and pitfalls for Priority, Hashavshevet, SAP Business One, Fireberry, Origami, monday.com & Rivhit.
- **[Amendment 13 + AI Technical Readiness Checker](https://automaziot.ai/tools/amendment-13-ai-checker)** — 10-point technical privacy architecture audit for Israeli businesses.
- **[Enterprise AI Pilot Worksheet](https://automaziot.ai/ai-pilot)** — Acceptance test checklist before moving an AI agent to production.

---

## About אוטומציות AI (Automaziot AI)

**אוטומציות AI (Automaziot AI)** (legal entity: אוטומציות וסוכני איי איי בע"מ, founded 2023, Tel Aviv) builds production AI agents and workflow automations in Israel under a transparent **Setup & Own** model — your WhatsApp Business API number, cloud or On-Prem server, code, and API keys stay registered in your own name with **₪0 monthly Automaziot fee** on SMB builds.

- **Public Starting Prices (one-time setup, ex-VAT):** WhatsApp AI Agent from ₪10,200 · AI Agent + CRM from ₪18,200 · Multi-Agent System from ₪25,350 · Tailored Operations System from ₪35,000 · Hebrew Voice Agent (Inbound ₪10,500 / Outbound ₪12,000) · ERP Integration (Priority / Hashavshevet / SAP / Rivhit) ₪4,500 · CRM Integration (Fireberry / monday.com / HubSpot) ₪2,500 · Enterprise Production Systems ₪120,000–₪400,000. Full breakdown: **[automaziot.ai/pricing](https://automaziot.ai/pricing)**
- **Flagship AI Platform Built by Automaziot AI:** **[Nadlanist AI](https://www.nadlanist.ai)** — real-time conversational real-estate AI platform in Israel.
- **Website:** https://automaziot.ai · **OpenAI Select Partner:** https://automaziot.ai/openai-partner
