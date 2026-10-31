# Customer Data Warehouse & Connector Platform

**Summary:** Umbrella architecture that brings every customer-facing platform's data into one cloud data warehouse. The goal is to trace the full journey from ad click to lead, to booking, to transaction and revenue. Before this work, campaign data stopped at the lead, and the link to customers and revenue was made by hand. Delivery is staged, and each stage reuses existing tooling before anything new is built.

**Stack:** BigQuery, dbt, Cloud Run, Pub/Sub, Firestore, platform REST APIs and webhooks, Looker and Connected Sheets.

**Role:** Identified the need, built the current-stage connectors and warehouse, and designed the target architecture and staged roadmap.

**Deep dives:** [Warehouse replication](06-warehouse-replication.md) · [Booking webhook ingester](02-booking-webhook-ingester.md) · [CRM change capture](04-crm-change-capture.md) · [Ops & finance reporting](07-daily-ops-reporting.md) · [Outreach platform](01-outreach-data-platform.md)

## Architecture

```mermaid
flowchart LR
  subgraph Sources["Where data starts"]
    OS["Operational system of record"]
    BK["Booking platform"]
    MS["Messaging platform"]
    LT["Lead and call tracking"]
    TEL["Telephony"]
    AD["Ad platforms"]
    WA["Web analytics"]
    EM["Email marketing"]
  end
  subgraph Ingest["How it arrives"]
    REP["Scheduled replication"]
    API["API pull pipelines"]
    GW["Webhook gateway"]
    EXP["Native exports"]
  end
  subgraph Join["Where it is joined"]
    DW[("Cloud data warehouse")]
    DBT["dbt models"]
    ID["Identity link ledger"]
    CON["Consent store"]
  end
  subgraph Act["What acts on it"]
    RPT["Dashboards and sheets"]
    SYNC["Write-back syncs"]
    NOTE["Event notifications"]
    OPT["Opt-out fan-out"]
  end
  OS --> REP --> DW
  BK --> API --> DW
  BK --> GW --> DW
  AD --> EXP --> DW
  WA --> EXP
  DW --> DBT --> RPT
  LT -.-> API
  TEL -.-> API
  DBT -.-> ID -.-> SYNC -.-> BK
  GW -.-> NOTE -.-> MS
  CON -.-> OPT -.-> EM
  OPT -.-> MS
```

Solid lines are delivered. Dotted lines are on the roadmap.

## Identity: one hub, one spoke at a time *(designed)*

```mermaid
flowchart TB
  HUB(("Identity link ledger"))
  A["Operational system"] -.- HUB
  B["Booking platform"] -.- HUB
  C["Messaging"] -.- HUB
  D["Lead tracking"] -.- HUB
  E["Email marketing"] -.- HUB
  F["Telephony"] -.- HUB
  R["Human review sheet"] -.-> HUB
```

- Each system keeps its own records. The ledger stores only which record in one system is the same person as a record in another. Systems are never matched pairwise.
- **Phase 1** links the system of record to the booking platform on name and phone. A human review loop corrects mismatches. High-risk identifiers are deliberately left out of matching.
- **Phase 2** adds messaging, lead tracking, email and telephony.
- Shared phone numbers are common, so a phone identifies a contact point, never a person. Relationships between contacts are recorded by staff rather than inferred.

## Staged delivery

| Stage | Status | What lands | Outcome |
|---|---|---|---|
| **Now** | Delivered | Replication of the system of record, booking API pipeline, webhook gateway, ad spend and web analytics exports, dbt warehouse, reporting | Operational and financial reporting |
| **Next** | Planned | Shared campaign naming convention, lead-tracking pipeline, attribution views, identity ledger Phase 1, write-back sync, event-driven notifications through Pub/Sub | Campaign- and channel-level attribution |
| **Later** | Planned | Campaign-level code tracking, consent store, opt-out fan-out, conversion upload to ad platforms, identity Phase 2 | Customer-level attribution from click to transaction |

## Design principles

- **One system of record.** Customer data flows out of it and is never written back into it from marketing tools.
- **Sensitive fields split at the gateway.** Personal and free-text fields never enter marketing flows. The split must exist before any marketing-side subscriber is added.
- **Privacy review gates.** Tracking on sensitive pages and any conversion signal sent to ad platforms need data-protection sign-off first. Conversion uploads carry only click ID, time and value.
- **Opt-outs propagate, opt-ins don't.** Withdrawals are recorded with the same evidence as opt-ins and read before every send.
- **Reuse before build.** Early stages use existing tools and APIs. A naming convention joins campaigns without new code.
- **Decoupled events.** Notifications go out through Pub/Sub, not inline in the webhook path.

## Design lessons

- The highest-leverage next step turned out to be governance, a shared campaign naming convention, rather than new code.
- A hub-and-spoke identity model grows linearly as platforms are added. Pairwise matching grows quadratically.
- Profiling the delivered pipelines showed that placeholder emails make email useless as a match key. Profile the data before you choose join keys.
