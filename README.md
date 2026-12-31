# Signal-to-CRM Account Enrichment & Scoring Pipeline

An automated GTM data pipeline that ingests target company signals via REST API/webhooks, deduplicates accounts and contacts in SQL, scores ICP fit using the **Anthropic Claude API** with structured JSON validation, and prepares actionable outbound context for sales teams.

## Architecture
```text
REST API / Webhook Signals
        │
        ▼
Ingestion & Normalization (Python + Pydantic)
        │
        ▼
Deduplication & Storage (SQLite / PostgreSQL)
        │
        ▼
Claude API Enrichment & ICP Scoring (Structured JSON + Retries)
        │
        ▼
CRM / Outbound Alert Payload (Webhook-ready)
