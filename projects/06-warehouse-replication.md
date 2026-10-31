# Warehouse Replication Architecture

*Part of the [Customer Data Warehouse & Connector Platform](10-data-warehouse-platform.md).*

**Summary:** Architecture and decision work for replicating an operational system into a cloud data warehouse every hour, with privacy controls, to isolate analytics workloads from the transactional system. This is mainly a design and evaluation project, backed by infrastructure-as-code scaffolding.

**Stack:** Terraform (Google provider), Bash, Compute Engine, a managed relational database, BigQuery, BigQuery Data Transfer Service, Cloud Monitoring.

**Role:** Option evaluation, architecture, security hardening and migration planning.

## Architecture

```mermaid
flowchart LR
  A["Operational system"] --> B["Replication agent"]
  B --> C["Relational landing tier"]
  C -->|"Hourly batch transfer"| D["Raw warehouse layer"]
  D --> E["Curated and masked layer"]
  E --> F["Dashboards"]
  E --> G["Customer-facing apps"]
  E --> H["Attribution and entity resolution"]
  I["Terraform plumbing"] -.-> D
  I -.-> J["Alerts - failure and freshness"]
  D -.-> J
```

## How it works

```mermaid
flowchart TB
  O["Replication options"] --> R["Weighted scoring rubric"]
  R --> W["Selected: managed batch transfer"]
  R --> FB["Fallback: CDC streaming if sub-hourly needed"]
  W --> P["Staged plan"]
  P --> P1["Inventory"] --> P2["Pilot"] --> P3["Build"] --> P4["Cutover with parity checks"] --> P5["Cost reduction"]
```

## Highlights

- **Managed replication, no custom pipeline code.** Scheduled transfers run over private connectivity.
- **Mask at read time on one stored copy,** using policy tags, dynamic masking and authorised views, with identity-based access and a full audit trail.
- **Secrets kept out of Terraform state.** Credentials and the transfer configuration are created by hand on purpose. Terraform covers only the network plumbing, datasets and alerts.
- **Network and host hardening** that follows least privilege, with audit logging.
- Monitoring with a freshness SLO.

## Lessons learned

- A managed batch transfer runs only one job per config at a time, so an overrun skips the next slot. Freshness alerting has to account for this.
- Private network peering is not transitive. Some topologies only show this when the connection is first made, and may need a proxy hop.
- Use prevent-destroy guards on resources that can't be recreated.
