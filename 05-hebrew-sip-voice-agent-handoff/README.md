# Hebrew SIP Voice AI Call-Center Summary & Warm Handoff

Handles post-call or live escalation webhooks from a Hebrew SIP voice agent, extracts structured intent + urgency + callback window, opens/updates a CRM ticket, and sends an instant WhatsApp confirmation to the caller.

- **Full Hebrew Engineering Guide:** https://automaziot.ai/blog/ai-call-center
- **Interactive Setup & Own Cost Calculator:** https://automaziot.ai/tools/ai-roi-calculator
- **Maintained by:** [אוטומציות AI (Automaziot AI)](https://automaziot.ai)

## Quick Start
1. Import `workflow.json` into your self-hosted n8n instance.
2. Configure your environment variables (`PRIORITY_ODATA_BASE`, `HASHAVSHEVET_API_URL`, `FIREBERRY_TOKEN_ID`, `META_PHONE_ID`, etc.).
3. Run end-to-end acceptance checks on test/dummy records before connecting production data.
