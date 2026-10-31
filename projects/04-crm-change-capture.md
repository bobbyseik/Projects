# CRM Change-Capture Pipeline

*Part of the [Customer Data Warehouse & Connector Platform](10-data-warehouse-platform.md).*

**Summary:** One-way change-capture layer. It finds changed records in an operational relational database and publishes them as schema-enforced events, which a downstream consumer upserts into a CRM. It covers contact changes, completed visits and paid invoices. Nothing is written back to the source.

**Stack:** TypeScript (strict) on Node 20, mysql2 with the Cloud SQL connector, Firestore, Pub/Sub (Protobuf/JSON schemas, ordering keys, dead-letter queues), Cloud Run jobs, Cloud Scheduler, Docker, the Node built-in test runner.

**Role:** Design, producer implementation and the consumer contract.

## Architecture

```mermaid
flowchart LR
  A[("Operational database")] --> B["Restricted views - privacy boundary"]
  B --> C["Poller job - scheduled"]
  D[("Cursor and config store")] <--> C
  C --> E["Event topics - schema enforced"]
  E -.-> F["Dead-letter queues"]
  E --> G["Consumer service"]
  G --> H["CRM upsert"]
  C -.-> K["Monitoring and alerts"]
```

## How it works

```mermaid
sequenceDiagram
  participant S as Scheduler
  participant P as Poller
  participant C as Cursor store
  participant V as Restricted views
  participant T as Topics
  S->>P: Trigger run
  P->>C: Read cursor
  P->>V: Read changes after cursor, lagged high-water mark
  V-->>P: Changed rows
  P->>P: Map to versioned envelopes, assert types
  P->>T: Publish with idempotency key
  T-->>P: All acks
  P->>C: Advance cursor, transactional
```

## Highlights

- **Read-only database views act as the privacy boundary.** They use column whitelists, exclude free text and run under a least-privilege account.
- **Composite keyset cursor** with a lagged high-water mark based on the database clock. It never skips rows that commit late and never livelocks when many rows share a timestamp.
- **Cursor advances only after every publish is acknowledged,** and the update is transactional to guard against overlapping runs.
- **Fail-closed.** A run aborts on a missing cursor, which avoids replaying the full history into API quotas. It also aborts on unexpected timestamp formats.
- **Strict typing** for consent flags. Money is carried as exact decimal strings.
- Per-entity feature flags held in config, so changes need no redeploy. Dry-run mode logs payload shape only.
- Versioned schemas, a written consumer contract, unit tests and an end-to-end harness.

## Lessons learned

- With a source that updates infrequently, minutes-to-hours latency is acceptable. Polling with a careful cursor beat a heavier CDC setup.
- Designing the consumer contract early let the producer and consumer be built by different owners.
