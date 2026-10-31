# Competency-Based Shift Scheduler

**Summary:** Internal web app for rostering staff. Every assignment is checked first against the staff member's approved competencies for that service. Other hard rules come next, then soft preferences rank the eligible candidates.

**Stack:** TypeScript, Next.js 15 (App Router, server actions, React 19), Tailwind CSS, Prisma ORM, PostgreSQL 16, NextAuth v5 (JWT sessions, bcrypt), Docker Compose with a multi-stage Dockerfile.

**Role:** Full-stack design and build.

## Architecture

```mermaid
flowchart LR
  A["Login - role based"] --> B["Web UI pages"]
  C["CSV import"] --> D["Server actions"]
  B --> D
  D --> E["Constraint engine"]
  E --> F["Scoring module"]
  F --> H[("PostgreSQL via Prisma")]
  D --> H
  H --> I["Schedule and dashboard views"]
  H --> J["Export route"]
```

## How it works

```mermaid
flowchart TB
  R["Assignment request"] --> C1{"Competent for this service?"}
  C1 -- "No" --> X["Blocked"]
  C1 -- "Yes" --> C2{"Other hard constraints pass?"}
  C2 -- "No" --> X
  C2 -- "Yes" --> S["Score soft preferences"]
  S --> RK["Rank candidates"]
  RK --> SV["Save assignment"]
```

## Highlights

- **Hard rules are never downgraded to warnings,** so an invalid roster can never be saved.
- **Constraint and scoring logic is kept apart from the UI,** which makes it easy to test and extend.
- Role-based access for admins, managers and staff.
- Leave requests feed directly into scheduling.
- Bulk CSV import and report export.
- One-command containerised setup with seeded demo data.

## Lessons learned

- A server-actions monolith kept the core logic small and readable, at around 1.4k lines.
- Separate dev and production Docker targets made onboarding and deployment the same workflow.
