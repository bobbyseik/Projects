# Outreach & Operations Data Platform

*Part of the [Customer Data Warehouse & Connector Platform](10-data-warehouse-platform.md).*

**Summary:** Multi-department analytics platform on a cloud data warehouse. Its first use case turns lapsed appointments into a daily, prioritised customer re-engagement list. It logs every contact attempt, keeps do-not-contact status in sync across channels and measures recovery impact against a control group.

**Stack:** SQL, dbt Core (BigQuery adapter), Python (Flask, gunicorn), Google Apps Script, Docker, Terraform, Cloud Build CI/CD, Cloud Run services and jobs, Cloud Scheduler, Secret Manager, pytest.

**Role:** Design, data modelling, infrastructure-as-code, integrations and CI guardrails.

## Architecture

```mermaid
flowchart LR
  A["Booking platform data"] --> D["Cloud data warehouse"]
  B["Operational system tables"] --> D
  C["Staff-maintained sheet tabs"] --> D
  D --> E["dbt nightly job on Cloud Run"]
  E --> F["Marts and history tables"]
  E --> G["Run status table"]
  F --> H["Apps Script morning load"]
  G --> H
  H --> I["Outreach sheet and dashboards"]
  I --> J["Integrations service"]
  J --> K["Messaging and call tools"]
  K --> J
  J --> I
```

## How it works

```mermaid
flowchart TB
  S["Sources"] --> ST["Staging views - explicit columns only"]
  ST --> INT["Intermediate - matching and case grouping"]
  INT --> EL["Eligibility, tiering, control holdout"]
  EL --> M["Marts - outreach queue, attribution, dashboards"]
  M --> H["Append-only history and snapshots"]
  M --> R{"Latest run OK and recent?"}
  R -- "Yes" --> L["Load into sheet"]
  R -- "No" --> X["Skip load, keep previous data"]
```

- One shared dbt project, with each department in its own folder, dataset, service account and nightly job.
- Layered models: sources, staging, intermediate, marts, history.
- A run-status gate stops downstream consumers from reading stale or failed builds.
- A small integrations service links the outreach sheet to messaging and call-centre tools. It handles webhook events, pre-fills contact details, syncs opt-outs and runs a daily compliance check on calls.

## Highlights

- **Control holdout group**, so recovery impact is measured rather than assumed.
- **Cross-channel do-not-contact handling.** It flags any call placed after an opt-out.
- **Privacy by design.** Staging selects explicit columns only. A CI check blocks sensitive column names and `SELECT *`. Test-failure storage is off. Logs hold IDs and counts only.
- **Protected history.** Irreplaceable history tables are excluded from full refresh. Production changes ship only through CI/CD.
- **Dry-run mode** with synthetic-only test fixtures.

## Lessons learned

- Sheet-backed external tables need impersonated credentials, which shaped the choice of dbt runtime.
