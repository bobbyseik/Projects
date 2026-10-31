# Project Portfolio

Summaries of data-engineering, integration and application projects built for a multi-site services business. Each page covers the problem, the architecture (with Mermaid diagrams), highlights and lessons learned.

Names of organisations, vendors and systems, along with all identifiers and business figures, have been left out on purpose. Third-party systems are described generically, for example "booking platform", "CRM" and "operational system".

## Projects

| # | Project | One-liner | Core stack |
|---|---|---|---|
| 10 | **[Customer Data Warehouse & Connector Platform](projects/10-data-warehouse-platform.md)** (umbrella) | Staged warehouse, connectors and identity hub tracing click to lead to revenue; projects 1, 2, 4, 6 and 7 sit within it | BigQuery, dbt, Cloud Run, Pub/Sub |
| 1 | [Outreach & Operations Data Platform](projects/01-outreach-data-platform.md) | Nightly dbt platform that drives customer re-engagement, with a control holdout and cross-channel opt-out sync | dbt, BigQuery, Flask, Apps Script, Terraform |
| 2 | [Booking Webhook Ingester](projects/02-booking-webhook-ingester.md) | Near-real-time, idempotent warehouse sync from a booking platform | Node.js, Cloud Run, Cloud Tasks, BigQuery |
| 3 | [Competency-Based Shift Scheduler](projects/03-shift-scheduler.md) | Roster app with a hard-constraint gate and soft-preference scoring | Next.js, Prisma, PostgreSQL, Docker |
| 4 | [CRM Change-Capture Pipeline](projects/04-crm-change-capture.md) | Cursor-based change capture into schema-enforced events for a CRM | TypeScript, Pub/Sub, Firestore, Cloud Run |
| 5 | [Contact-Validation Export Automation](projects/05-contact-validation-export.md) | Fail-closed portal automation, moved from an LLM agent to a deterministic script | Python, Playwright, Docker |
| 6 | [Warehouse Replication Architecture](projects/06-warehouse-replication.md) | Option evaluation and design for hourly, masked replication | Terraform, BigQuery DTS, Cloud SQL |
| 7 | [Daily Operations & Finance Reporting](projects/07-daily-ops-reporting.md) | Trusted daily metrics with a regression gate and closed-month change log | dbt, BigQuery, Apps Script |
| 8 | [Conversational Booking Gateway](projects/08-booking-chat-gateway.md) | Messaging-to-AI-agent gateway for booking, using MCP (in development) | FastAPI, Cloud Run, Vertex AI, MCP |
| 9 | [Audio Scribe](projects/09-audio-scribe.md) | Browser tool for speaker-labelled transcripts and summaries from a multimodal LLM (prototype) | React, TypeScript, Gemini API |

## How the pieces fit

```mermaid
flowchart LR
  subgraph Sources
    OS["Operational system"]
    BP["Booking platform"]
    VP["Vendor portal"]
  end
  subgraph Ingestion
    P6["6 - Hourly replication"]
    P2["2 - Webhook ingester"]
    P4["4 - Change capture"]
    P5["5 - Portal automation"]
  end
  subgraph Warehouse["10 - Data warehouse platform"]
    P7["7 - Ops and finance reporting"]
    P1["1 - Outreach platform"]
  end
  subgraph Consumers
    DASH["Dashboards and sheets"]
    CRM["CRM and marketing"]
    MSG["Messaging and call tools"]
  end
  OS --> P6 --> P7
  P6 --> P1
  BP --> P2 --> P1
  OS --> P4 --> CRM
  VP --> P5 --> CRM
  P7 --> DASH
  P1 --> DASH
  P1 --> MSG
  BP <--> P8["8 - Booking chat gateway"]
  MSG <--> P8
  subgraph StaffTools["Standalone staff tools"]
    P3["3 - Shift scheduler"]
    P9["9 - Audio scribe"]
  end
```

## Recurring themes

- **Privacy by design:** explicit column whitelists, CI checks for blocked fields, logs that hold only IDs and counts, masking at read time, and keeping record data out of LLM context in the data pipelines.
- **Constrained AI:** schema-validated LLM output, prompts that discourage invented content, and agents that rely on real tool results.
- **Fail closed:** jobs abort on missing state, unexpected formats or partial failure rather than write bad data.
- **Idempotency and replay safety:** MERGE upserts, idempotency keys, and cursors that advance only after acknowledgement.
- **Protected history:** append-only tables and snapshots excluded from full refresh.
- **Infrastructure as code and CI/CD:** Terraform, Cloud Build and GitHub Actions, with secrets kept out of state.
