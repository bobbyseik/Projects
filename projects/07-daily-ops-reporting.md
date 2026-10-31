# Daily Operations & Finance Reporting

*Part of the [Customer Data Warehouse & Connector Platform](10-data-warehouse-platform.md).*

**Summary:** Reporting layer for a multi-site services business. It turns a replicated operational database into trusted daily, monthly and period metrics for operations and finance teams.

**Stack:** BigQuery (partitioned and clustered tables, views, table functions, HyperLogLog++), dbt Core, Google Apps Script with Google Sheets, Looker (earlier front end), Terraform, Cloud Run jobs, Cloud Scheduler, Cloud Build CI.

**Role:** Data modelling, metric definitions, migration to dbt and finance reconciliation tooling.

## Architecture

```mermaid
flowchart LR
  A["Operational system"] --> B["Hourly raw mirror"]
  B --> C["dbt nightly job"]
  C --> D["Daily fact table"]
  C --> E["Append-only snapshot"]
  C --> F["Closed-month change log"]
  D --> G["Reporting views"]
  E --> G
  G --> H["Apps Script workbook"]
  G --> I["BI report"]
  G --> J["Validation functions"]
  H --> K["Ops dashboard sheets"]
  J --> L["Finance reconciliation"]
  M["Alerts and freshness checks"] -.-> C
```

## How it works

- The **daily fact table** has one row per site per day and is rebuilt in full every night, because upstream amends past periods.
- An **append-only snapshot** keeps balance history that the source system doesn't keep.
- **Approximate distinct counts** (HLL sketches) give unique customers by day, month and organisation without exposing identifiers.
- **Validation table functions** return the transaction-level records behind any figure, over a bounded date range.
- A **closed-month change log** records late amendments at the source.

## Highlights

- **Regression gate.** Known figures must match exactly. A number that moves is treated as a bug until recomputing from raw data proves upstream changed.
- **Measures derived once, after aggregation,** so every report stays consistent.
- **Privacy by design.** Outputs contain no customer identifiers, CI checks for blocked columns, and finance-facing objects only ever gain columns, so downstream sheets never break silently.
- **Staged migration** from a hand-deployed scheduled query and stored procedure to dbt, with a backed-up cutover.
- A measure dictionary and a plain-English guide for non-technical staff.

## Lessons learned

- When the source rewrites history, a full nightly rebuild plus protected append-only history is simpler and safer than incremental logic.
- A finance team trusts numbers they can drill into, so validation extracts were as important as the dashboard.
