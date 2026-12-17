---
doc: plan
feature: <name>
status: draft
updated: YYYY-MM-DD
---

<!-- Copy to docs/06-plans/<name>.md. The file name must match the spec: docs/01-features/<name>.md -->

# Plan: <Feature name>

> **Purpose:** Breaks the approved spec for <Feature name> into small tasks. Tick each task and update `updated` before stopping for review.

## Spec link

- **Spec:** [<name>.md](../01-features/<name>.md)
- **Spec status when this plan was written:** approved <!-- must be approved -->
- **Spec `updated` date used:** YYYY-MM-DD <!-- if the spec changes, follow plan rule 8 in README.md -->
- **Blocked by:** <!-- open questions this plan depends on, with the tasks they block, e.g. [open question #N](../00-product/open-questions.md#questions) → T3. Write "none" if none -->

## Approach

<!-- 2–5 sentences: the main technical approach. Link any ADR this needs in ../03-decisions/. No new requirements. -->

## Files to create / change

| File | Create / Change | Why | Task # |
|---|---|---|---|
| | | | |

## Task checklist

Rules:
- One task = one commit. Do the tasks in order.
- Claude Code implements a task, runs its test and the full test suite, ticks the box, checks [review-checklist.md](../04-guides/review-checklist.md), then **stops for review**.
- The product owner reviews with the same checklist.
- Commit only after the product owner approves. The code, the tick and the doc updates go in one commit. Then show the next task and wait for confirmation.

- [ ] **T1 — <short title>**
  - Change: <what this task does>
  - Proved by test: `<test file path>` → `<test name>` — <what it asserts>
    <!-- Examples:
         backend: `<path of the test file>` → `refuses an expired link`
         frontend: `<path of the test file>` → `shows the error message` -->
    <!-- No automated test possible? Write: manual — <what to check> (why no automated test) -->
  - Covers: AC-<N>[, AC-<N>] <!-- or "none" if this task covers no criterion -->
  - Commit: `<commit message>`

- [ ] **T2 — <short title>**
  - Change:
  - Proved by test: `<test file path>` → `<test name>` — <what it asserts>
  - Covers: AC-<N> <!-- or "none" -->
  - Commit: ``

## Acceptance criteria coverage

Every AC in the spec must be listed here. A plan with an empty "Proved by" cell is not approved.

| AC | Proved by (task # + test, or manual) | Status |
|---|---|---|
| AC-1 | | pending |

Status: `pending` = not proved yet · `passing` = automated test passes · `checked` = manual check done.

## Risks

| Risk | Impact | Mitigation |
|---|---|---|
| | | |

## Review notes

| Date | Reviewer | Note | Resolved? |
|---|---|---|---|
| | | | |
