---
doc: project-start
status: draft
updated: 2026-12-17
---

# Project Start

> **Purpose:** The progress of `/start-project`, and which optional documents this project uses.

## Stages

One stage = one review and one commit. Tick a stage in its own commit, after the product owner approves it.

- [x] **S1 — Product overview:** `docs/00-product/overview.md`
- [x] **S2 — Project guide and terms:** `CLAUDE.md`, `docs/00-product/glossary.md`, `docs/00-product/open-questions.md`, and the table below
- [x] **S3 — Technology:** `docs/02-architecture/overview.md`, ADRs in `docs/03-decisions/`
- [x] **S4 — Data, access and rules:** the other documents in `docs/02-architecture/` that this project uses
- [ ] **S5 — Guides:** `coding-standards.md`, `testing-strategy.md` and `review-checklist.md` in `docs/04-guides/`
- [ ] **S6 — Reference data and design:** files in `docs/05-reference/`, `information-architecture.md` and `visual-design.md` in `docs/07-design/`
- [ ] **S7a — Roadmap:** `docs/00-product/roadmap.md`
- [ ] **S7b — Final check:** all documents checked, nothing written except fixes

## Optional documents

Claude suggests, the product owner decides. If the answer changes later, copy the document's template, update this table and add the document to `CLAUDE.md`.

| Document | Use it when | Used? (yes / no) | Reason |
|---|---|---|---|
| `02-architecture/settings-registry.md` | The admin or the user can change a value | yes | The admin changes values such as the notification email address, the budget ranges and the auto-reply text |
| `02-architecture/feature-access.md` | There are plans, limits or credits | no | No plans, plan limits or credits |
| `02-architecture/ai-guidelines.md` | The product uses AI | no | No AI in the product |
| `02-architecture/api-conventions.md` | The product has an API for another system, an app or an extension | yes | The website and the backend are two separate applications ([ADR 0001](03-decisions/0001-separate-website-and-backend.md)) |
| `02-architecture/<system>-contract.md` | A separate system of ours sends data to the product, or receives it | no | No other system of ours is connected |
| `05-reference/` files | The product depends on checked lists, mappings or scoring rules | no | No checked lists, mappings or scores |
| `07-design/information-architecture.md`, `visual-design.md` | The product has screens | yes | Two surfaces with many pages |

Always used: `CLAUDE.md`, everything in `00-product/`, `02-architecture/overview.md`, `data-model.md`, `security-privacy.md`, and the guides in `04-guides/`.
