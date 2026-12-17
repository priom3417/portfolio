---
doc: testing-strategy
status: draft
updated: YYYY-MM-DD
---

<!-- Copy to testing-strategy.md. -->

# Testing Strategy

> **Purpose:** What kind of test each task needs, and which product rules must always be protected by tests.

## Principles

1. Every task is proved by a test. ([plan rule 5](../06-plans/README.md#rules))
2. Every acceptance criterion in a spec is proved by at least one automated test. If an automated test is not possible, the plan has a manual check that says what to check and why (see [Manual checks](#manual-checks)). Link each test to its criterion with `Covers: AC-N` in the plan. See the plan template's [coverage section](../06-plans/_template.md#acceptance-criteria-coverage).
3. A task is not finished until the full test suite passes. ([review-checklist: Tests](review-checklist.md#tests))
4. Automated backend and frontend tests are required. ([coding-standards.md](coding-standards.md))

## Test levels

| Level | What it proves | Example in {{PROJECT_NAME}} | Tool |
|---|---|---|---|
| Unit | One rule or calculation works in isolation | | |
| Feature / API | An endpoint works end to end inside the backend | | |
| Integration (queue, scheduler) | Background and scheduled work runs and saves the right result | | |
| Frontend | A screen behaves as the spec's UI section says | | |
| End-to-end | A full user flow works across frontend and backend | | |

Why these tools: <link the ADR>.

Paths: <where each kind of test is kept>.

## What to test per task type

| Task type | Minimum test |
|---|---|
| Migration / model | The model saves and reads correctly and its constraints hold |
| Service / business logic | Unit test for each rule and edge case in the spec |
| API endpoint | Success, validation error, unauthenticated access and another customer's data |
| Background / scheduled job | The job runs and saves the expected result |
| AI service layer | Test with the service-layer fake; never call a real provider |
| Admin setting | Changing the setting changes behaviour (the value is not hard-coded) |
| UI screen | Frontend test for the behaviour in the spec's UI section |
| Docs / config only | `manual` check (see [Manual checks](#manual-checks)) |

## Product rule tests

These tests must never break. One row for each non-negotiable rule in [CLAUDE.md](../../CLAUDE.md), plus the rows below that apply.

| Rule | Test idea | Source |
|---|---|---|
| <rule from CLAUDE.md> | <what must never happen, and how a test shows it> | <link> |
| Data isolation | A customer cannot read or change another customer's data | [security-privacy.md](../02-architecture/security-privacy.md#access--data-isolation) |
| Private files | Sensitive files cannot be opened through a public URL | [security-privacy.md](../02-architecture/security-privacy.md#file-storage) |
| Values come from settings | Changing each setting changes behaviour | [settings-registry.md](../02-architecture/settings-registry.md) |
| No hard-coded plan names | Renaming a Plan or changing its Feature Access still gives the correct access | [feature-access.md](../02-architecture/feature-access.md) |

## External services in tests

Tests never call real external services. Use fakes or mocks for:

| Service | Rule |
|---|---|
| Payment gateways | Never a real payment |
| Email / SMS | Never a real message |
| AI provider | A fake of the AI service layer |
| <other> | |

Method: <the framework's fakes>.

## Test data

- <Factories> create test models. <Seeders> hold reference and demo data.
- Reference data from [05-reference](../05-reference/README.md) may be seeded only from files with `status: verified`.
- If a test needs reference data that is not verified yet, do not invent it as real data. Put it in a clearly named **test fixture**, kept separate from the seeders. Location: <path>.
- Never use a real person's data.

## Manual checks

- Use a manual check only when an automated test is not possible.
- Write it in the task's "Proved by test" line: `manual — <what to check> (why no automated test)`. ([plan rule 5](../06-plans/README.md#rules))
- The same format applies to an acceptance criterion that cannot have an automated test.
- Record the result in the plan's [Review notes](../06-plans/_template.md#review-notes), with the task number.

## Running tests & CI

- Run all tests: <!-- TODO: project-setup --> One command, on a test database that is separate from the development data.
- CI: <tool, and from when; link the ADR>
- The same command is in the "Commands" section of [CLAUDE.md](../../CLAUDE.md).
