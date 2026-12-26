# Israeli Privacy Law Amendment 13 — PII Minimization & Audit Middleware

Pre-LLM middleware pattern for Israeli organizations: strips/tokenizes 9-digit Israeli ID numbers (Teudat Zehut), credit card digits, and sensitive fields before sending text to external LLMs, logs access metadata to an internal audit table, and re-hydrates tokens strictly inside owned infrastructure.

- **Full Hebrew Engineering Guide:** https://automaziot.ai/blog/amendment-13-ai
- **Interactive Setup & Own Cost Calculator:** https://automaziot.ai/tools/ai-roi-calculator
- **Maintained by:** [אוטומציות AI (Automaziot AI)](https://automaziot.ai)

## Quick Start
1. Import `workflow.json` into your self-hosted n8n instance.
2. Configure your environment variables (`PRIORITY_ODATA_BASE`, `HASHAVSHEVET_API_URL`, `FIREBERRY_TOKEN_ID`, `META_PHONE_ID`, etc.).
3. Run end-to-end acceptance checks on test/dummy records before connecting production data.
