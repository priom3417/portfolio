<!-- Copy to overview.md. -->
# Architecture Overview

Priorities: <e.g. maintainability, development speed, reliability, future scalability>.

## Tech stack
<!-- Delete the layers this product does not need. Every choice gets an ADR. A layer that can wait: write "Not decided" and link the open question. -->

| Layer | Choice | Why (link ADR) |
|---|---|---|
| Backend | | |
| Frontend, per surface | | |
| Auth | | |
| Database | | |
| Data isolation between customers | | |
| Queue & background jobs | | |
| Search | | |
| File storage | | |
| PDF or other generated files | | |
| Email / SMS / push | | |
| Payments | | |
| AI | | |
| UI text in several languages | | |
| Hosting & backups | | |
| Local development | | |
| Testing, code style & CI | | |

## System diagram
<!-- Surfaces, the application, the database, queues, outside services. Keep it to one screen. -->
```mermaid
flowchart LR
  USER[User Portal] --> APP[Application]
  ADMIN[Admin Portal] --> APP
  LAND[Landing Page] --> APP
  APP --> DB[(Database)]
  APP --> QUEUE[Background jobs]
  APP --> EXT[Outside services]
```

## Background work
<!-- What starts each background job, and what it does. Link the overview section with the rule. -->

| Work | Started by | Rule |
|---|---|---|
| | | |

## Other systems of ours
<!-- Delete if there are none. One block per separate system: what it does, what this product does, and its contract file. -->

| <Other system> | {{PROJECT_NAME}} |
|---|---|
| | |

## AI integration
<!-- Delete if the product uses no AI. -->
All AI calls go through a **replaceable service layer**. Provider-specific logic must not leak into core business logic.
AI rules, use cases and prompt structure: [ai-guidelines.md](ai-guidelines.md).

## File storage
Private storage for: <file types>. **Sensitive documents must never be publicly accessible.**
Personal data inventory and privacy rules: [security-privacy.md](security-privacy.md).

## Repository structure
<!-- Filled in by the project-setup feature, updated when a folder is added. -->

| Path | What lives there |
|---|---|
| `docs` | Product and technical docs |

## Multi-tenancy
See [security-privacy.md: Access & data isolation](security-privacy.md#access--data-isolation).

## External services
- <Service> — <what it is used for>

What data each service may receive: [security-privacy.md: Third-party services](security-privacy.md#third-party-services).
