# Hashavshevet Invoice PDF Intake & Allocation Number Validator

Polls supplier invoice inbox, merges/extracts structured fields from PDF attachments, validates Israeli Tax Authority Allocation Number (9 digits required above ILS 5,000 ex-VAT), checks Hashavshevet H-Web/H-Connect for duplicate vendor+invoice numbers, and stages a draft batch for accounting review.

- **Full Hebrew Engineering Guide:** https://automaziot.ai/blog/hashavshevet-api
- **Interactive Setup & Own Cost Calculator:** https://automaziot.ai/tools/ai-roi-calculator
- **Maintained by:** [אוטומציות AI (Automaziot AI)](https://automaziot.ai)

## Quick Start
1. Import `workflow.json` into your self-hosted n8n instance.
2. Configure your environment variables (`PRIORITY_ODATA_BASE`, `HASHAVSHEVET_API_URL`, `FIREBERRY_TOKEN_ID`, `META_PHONE_ID`, etc.).
3. Run end-to-end acceptance checks on test/dummy records before connecting production data.
