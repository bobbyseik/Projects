# Conversational Booking Gateway

**Summary:** Serverless gateway between a messaging app and a hosted AI agent that handles appointment booking. The agent finds and uses the booking platform's tools over MCP. *Status: in development.*

**Stack:** Python 3.12, FastAPI, uvicorn, httpx, google-auth, Secret Manager, Docker on Cloud Run, Vertex AI Agent Engine (Google ADK, Gemini), MCP.

**Role:** Gateway design and build, plus agent integration.

## Architecture

```mermaid
flowchart LR
  U["User"] --> M["Messaging platform"]
  M -->|"webhook"| G["Gateway - Cloud Run"]
  G --> A["Hosted AI agent"]
  A -->|"MCP tools"| B["Booking platform"]
  G --> M
  S[("Secret Manager")] -.-> G
```

## How it works

```mermaid
sequenceDiagram
  participant U as User
  participant M as Messaging platform
  participant G as Gateway
  participant A as Hosted agent
  participant B as Booking platform
  U->>M: Sends message
  M->>G: Webhook POST
  G-->>M: Acknowledge immediately
  G->>A: Stream query with turn text
  A->>B: Tool call via MCP
  B-->>A: Availability or booking result
  A-->>G: Reply text
  G->>M: Send reply
  M->>U: Deliver reply
```

## Highlights

- **Acknowledge first, work in the background,** to meet the messaging platform's short webhook timeout.
- **Thin, plain-text relay.** The gateway holds no booking API schemas. The agent finds its tools over MCP.
- **A fallback reply** goes out when the agent errors or times out, so every turn gets an answer.
- **Logs hold only identifiers and status,** never message content.
- Webhook authentication and a dry-run mode.

## Lessons learned

- Background work on Cloud Run needs always-on CPU, which is easy to miss at deploy time.
- With multiple instances, deduplication needs shared storage. That is the planned next step.
- Agents must be grounded in real tool results. Without its tools, a model will confidently invent options, so tool availability must be a hard precondition.
