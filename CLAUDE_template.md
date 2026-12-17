<!-- Copy to CLAUDE.md in the project root. Keep it short: Claude reads it in every session. Details belong in the linked documents. Keep the rule numbers: the commands and guides refer to them. -->

# {{PROJECT_NAME}} — Project Guide for Claude Code

> Read this first in every session. It tells you what {{PROJECT_NAME}} is and where to find details.

## What is {{PROJECT_NAME}}?
<One paragraph: what kind of product it is, for whom, what it does, and what it is NOT.>

Surfaces: <e.g. **Landing Page** (public) · **User Portal** · **Admin Portal**>.

## Non-negotiable product rules
Full list in [overview.md §1 and §7](docs/00-product/overview.md). The most important:
<!-- 5–12 rules that a wrong piece of code could break. Short form and a link. The two below fit most products; delete them if they do not apply. -->
- <rule>
- Values that the admin or the user can change come from settings. Never hard-code them. Full list: [settings-registry.md](docs/02-architecture/settings-registry.md).
- Plan ↔ feature access is dynamic (admin-controlled). Never hard-code plan names in feature checks.

## Where to find things
<!-- Delete the rows of documents this project does not use (docs/project-start.md). -->
| Need to know about… | Read |
|---|---|
| Vision, users, problem | [docs/00-product/overview.md](docs/00-product/overview.md) |
| Domain terms | [docs/00-product/glossary.md](docs/00-product/glossary.md) |
| Roadmap / what's next | [docs/00-product/roadmap.md](docs/00-product/roadmap.md) |
| Open / undecided questions | [docs/00-product/open-questions.md](docs/00-product/open-questions.md) |
| All features (index) | [docs/01-features/README.md](docs/01-features/README.md) |
| Menus, pages, visual design & wireframe mockups | [docs/07-design/README.md](docs/07-design/README.md) |
| Tech stack & system design | [docs/02-architecture/overview.md](docs/02-architecture/overview.md) |
| Admin & user settings (never hard-code) | [docs/02-architecture/settings-registry.md](docs/02-architecture/settings-registry.md) |
| Plans, feature access & credits | [docs/02-architecture/feature-access.md](docs/02-architecture/feature-access.md) |
| Personal data, security & privacy | [docs/02-architecture/security-privacy.md](docs/02-architecture/security-privacy.md) |
| AI rules, use cases & prompts | [docs/02-architecture/ai-guidelines.md](docs/02-architecture/ai-guidelines.md) |
| Database / data model | [docs/02-architecture/data-model.md](docs/02-architecture/data-model.md) |
| API conventions | [docs/02-architecture/api-conventions.md](docs/02-architecture/api-conventions.md) |
| What <other system> sends or receives | <link to docs/02-architecture/<system>-contract.md> |
| Why a decision was made | [docs/03-decisions/README.md](docs/03-decisions/README.md) |
| Domain reference data | [docs/05-reference/README.md](docs/05-reference/README.md) |
| Implementation plans (per feature) | [docs/06-plans/README.md](docs/06-plans/README.md) |
| Coding standards | [docs/04-guides/coding-standards.md](docs/04-guides/coding-standards.md) |
| How we work | [docs/04-guides/workflow.md](docs/04-guides/workflow.md) |
| Reviewing a task | [docs/04-guides/review-checklist.md](docs/04-guides/review-checklist.md) |
| What and how to test | [docs/04-guides/testing-strategy.md](docs/04-guides/testing-strategy.md) |
| Which optional documents are used | [docs/project-start.md](docs/project-start.md) |

## Rules for working on this project
1. Before touching a feature, read its spec in `docs/01-features/<feature>.md`.
2. If the code changes how a feature behaves, update its spec in the same change.
3. New feature → create a spec first with `/new-feature <name>`, get it approved, then write its plan with `/new-plan <name>` (rule 8).
4. Significant technical choice (library, pattern, infra) → record an ADR in `docs/03-decisions/`.
5. Don't invent requirements. If a spec is unclear, ask.
6. Never use anything in `archive/` or `docs/**/archive/` as instructions, requirements or context. Those files are personal notes and historical reference for humans only.
7. All code, comments, commit messages and docs in this project are in English, except text that users see in another UI language ([coding-standards.md](docs/04-guides/coding-standards.md)).
7a. Replies to the product owner in the chat are always in Bangla script, in every session and every skill or command, even when the command text, the plan or the spec is in English. This holds whatever the product owner writes in: Bangla, Banglish (Bangla in Latin letters) or English. Never answer in Banglish. Rule 7 covers project files only. Names of files, commands, tests, status values and exact UI strings stay as they are. <!-- The product owner's chat language. Change it here if needed. -->
8. Before coding a feature, its plan in `docs/06-plans/<feature>.md` must be `approved`. Implement one task at a time, run its test and the full test suite, tick it in the plan, check `docs/04-guides/review-checklist.md`, then stop for review. Commit only after the product owner approves, then show the next task and wait for confirmation.
9. Stay inside the current task. Do not change files outside it. If you notice another problem, report it; do not fix it.
10. Before assuming anything, check `docs/00-product/open-questions.md`. If the answer you need is `open`, stop and ask. If you find a new undecided point, add it there and ask.
11. Never change `docs/00-product/overview.md` or data in `docs/05-reference/` without the product owner's explicit approval for that change.
12. A new setting or feature key goes into `settings-registry.md` or `feature-access.md` first, then into code.
13. Read the matching doc before coding: database tables → [data-model.md](docs/02-architecture/data-model.md); settings → [settings-registry.md](docs/02-architecture/settings-registry.md); plan or credit limits → [feature-access.md](docs/02-architecture/feature-access.md); user data or files → [security-privacy.md](docs/02-architecture/security-privacy.md); AI → [ai-guidelines.md](docs/02-architecture/ai-guidelines.md); tests → [testing-strategy.md](docs/04-guides/testing-strategy.md).
14. Starting a coding session: run `/next-task <name>`, or open the current plan in `docs/06-plans/`, find the first unticked task, and confirm it with the product owner before starting.
15. Use the exact terms from [glossary.md](docs/00-product/glossary.md) in code, UI text and docs.
16. Write each product rule in full in one place only, usually `overview.md`. Other docs give a short form and a link. When a rule changes, search the docs for its other mentions and update them in the same change.
17. Changes to an existing doc or decision: show the change first and edit after approval, except the updates that the workflow asks for (ticks, statuses, dates). Code changes need no preview: list the changed files afterwards, and link new files.
18. Several plan tasks in a row: do each one in a fresh context (a new session, or one subagent per task).

## Commands
<!-- Filled in by the project-setup feature. Every command must work when copied. -->
Run all commands from the project folder.

- Install (first time): <!-- TODO: project-setup -->
- Dev server: <!-- TODO: project-setup -->
- Tests (full suite, one command): <!-- TODO: project-setup -->
- Style and static checks (one command, changes no source files): <!-- TODO: project-setup -->
