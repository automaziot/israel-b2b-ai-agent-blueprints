# Fireberry CRM + Official WhatsApp Business API AI Agent

Two-way WhatsApp AI qualification & service agent synced with Fireberry CRM (`tokenid` header). Detects expired 24-hour Meta service windows and falls back automatically to an approved Utility template; escalates ambiguous requests as a Fireberry Task.

- **Full Hebrew Engineering Guide:** https://automaziot.ai/blog/fireberry-whatsapp-ai
- **Interactive Setup & Own Cost Calculator:** https://automaziot.ai/tools/ai-roi-calculator
- **Maintained by:** [אוטומציות AI (Automaziot AI)](https://automaziot.ai)

## Quick Start
1. Import `workflow.json` into your self-hosted n8n instance.
2. Configure your environment variables (`PRIORITY_ODATA_BASE`, `HASHAVSHEVET_API_URL`, `FIREBERRY_TOKEN_ID`, `META_PHONE_ID`, etc.).
3. Run end-to-end acceptance checks on test/dummy records before connecting production data.
