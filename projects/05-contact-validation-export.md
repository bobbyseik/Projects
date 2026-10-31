# Contact-Validation Export Automation

**Summary:** Scheduled, unattended job that extracts contact-validation status from a vendor web portal across multiple locations. It produces a deduplicated snapshot and a change history for downstream CRM and marketing use.

**Stack:** Python 3, Playwright (Chromium), a JavaScript DOM-extraction routine, Docker, an OS-level scheduler.

**Role:** Design, deterministic automation and operations runbooks.

## Architecture

```mermaid
flowchart LR
  A["Scheduler"] --> B["Orchestrator - Python"]
  B --> C["Headless browser - Playwright"]
  C --> D["Vendor portal report"]
  D --> E["Per-location extract and guards"]
  E --> F["Pipeline - union and dedupe"]
  F --> G{"All locations OK?"}
  G -- "No" --> H["Write nothing, log failure"]
  G -- "Yes" --> I["Snapshot and change log"]
  F --> J["Run log - counts only"]
  J --> K["External health check"]
  K --> L["Alert"]
  I --> M["Downstream CRM use"]
```

## How it works

1. For each location, the browser switches context, applies a single filter and reads the filter back to confirm it took. It then generates the report and extracts only whitelisted columns.
2. The pipeline unions every location's output, dedupes on record key and diffs the result against the previous snapshot.
3. Changes are classified as new, validated, unvalidated or removed. The change log keeps a rolling window and warns on high churn.
4. A health check outside the process watches the run log for failure or staleness.

## Highlights

- **All-or-nothing runs.** If any location fails, nothing is written.
- **Fail-closed guards:** login-page detection, filter read-back, unexpected-column detection, a row ceiling and count reconciliation.
- **Data minimisation.** A deterministic script was chosen over an LLM-driven agent, so record data is never sent to a model. Filtered per-location passes greatly reduce the number of records handled.
- **Safe migration.** The proven extraction and pipeline code was reused unchanged, so diffing outputs validated the migration.
- Distinct exit codes separate run failures from environment failures.

## Lessons learned

- Portal automation fails on stale coordinates, hidden controls and filter resets. Selector-only actions, each followed by a verify step, fixed that.
- Authentication is session-based, with no stored credentials. A vendor API is the preferred long-term route.
