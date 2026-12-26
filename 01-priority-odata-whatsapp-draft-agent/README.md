# Priority ERP OData + WhatsApp AI Draft-Approval Agent

Receives inbound Meta WhatsApp Cloud API messages, authenticates to Priority ERP REST/OData (`CUSTOMERS`, `ORDERS`), retrieves live order status, and creates a draft-only quote/order queue requiring human manager approval before final ERP write.

- **Full Hebrew Engineering Guide:** https://automaziot.ai/blog/priority-whatsapp
- **Interactive Setup & Own Cost Calculator:** https://automaziot.ai/tools/ai-roi-calculator
- **Maintained by:** [אוטומציות AI (Automaziot AI)](https://automaziot.ai)

## Quick Start
1. Import `workflow.json` into your self-hosted n8n instance.
2. Configure your environment variables (`PRIORITY_ODATA_BASE`, `HASHAVSHEVET_API_URL`, `FIREBERRY_TOKEN_ID`, `META_PHONE_ID`, etc.).
3. Run end-to-end acceptance checks on test/dummy records before connecting production data.
