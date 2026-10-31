# Booking Webhook Ingester

*Part of the [Customer Data Warehouse & Connector Platform](10-data-warehouse-platform.md).*

**Summary:** Serverless service that keeps a near-real-time warehouse copy of appointments from an online booking platform. It receives create, change and cancel notifications. For each one it fetches the full record from the platform's REST API and upserts it idempotently.

**Stack:** Node.js, Google Cloud Functions Framework on Cloud Run, BigQuery, Firestore, Cloud Tasks, Secret Manager, axios, Jest and supertest, ESLint and Prettier, GitHub Actions CI.

**Role:** Design, build, testing and production hardening.

## Architecture

```mermaid
flowchart LR
  A["Booking platform"] -->|"webhook"| B["Receiver - Cloud Run"]
  B --> C["Validator"]
  C -->|"async mode"| D["Task queue"]
  D --> E["Private worker"]
  C -->|"inline mode"| F["Processing"]
  E --> F
  F --> G["Platform API client"]
  G -->|"full record"| H["Transformer"]
  H --> I["Write coalescer"]
  I --> J["Cloud data warehouse"]
  F --> L["Attempt log"]
  L --> J
  G --> M[("Shared token cache")]
```

## How it works

```mermaid
sequenceDiagram
  participant P as Booking platform
  participant R as Receiver
  participant Q as Task queue
  participant W as Worker
  participant API as Platform API
  participant DW as Warehouse
  P->>R: Webhook - id, type
  R->>Q: Enqueue envelope only
  R-->>P: 200 OK, fast
  Q->>W: Deliver task
  W->>API: Fetch full record
  API-->>W: Record
  W->>DW: Coalesced MERGE upsert
  W->>DW: Log attempt
```

## Highlights

- **Idempotent MERGE upserts.** Redelivered webhooks never create duplicates. Cancellations are soft-deleted.
- **Write coalescing.** Writes that arrive close together are batched into one statement, which keeps the service under the warehouse's limit on concurrent DML.
- **Shared auth-token cache** with a distributed lease, so only one instance logs in at a time. It also handles auth throttling.
- **Optional async mode.** A public receiver enqueues and a private worker processes, with rate limits and a long retry window.
- **Fail loudly.** The service returns 5xx when a write has not landed durably, so upstream retries recover from transient errors.
- **Privacy.** Queue tasks carry only the webhook envelope, never customer data.
- Backfill tooling, failed-webhook analysis scripts, and unit, integration and smoke tests.

## Lessons learned

- Measured retry amplification and slow responses drove the design, first towards coalescing and then towards queue-based async processing.
- Splitting retries on DML contention was rejected, because it adds load instead of relieving it.
