---
doc: plans-index
status: draft
updated: 2026-12-18
---

# Implementation Plans

> **Purpose:** One implementation plan per feature: an approved spec broken into small technical tasks, each one commit.

## Where plans fit

Roadmap → Spec (`approved`) → **Plan (`approved`)** → one task at a time → feature `done`.

The full process is in [workflow.md](../04-guides/workflow.md).

## Rules

1. **File name = spec name.** Spec `01-features/auth.md` → plan `06-plans/auth.md`. Copy [_template.md](_template.md) (or run `/new-plan <name>`).
2. **Approved spec only.** Do not write a plan for a spec that is not `approved`.
3. **No new requirements.** A plan only says *how* to build the spec. If anything is unclear, ask first: see "Questions before writing" in [workflow.md](../04-guides/workflow.md).
4. **One task = one commit.** Keep tasks small enough to review in one sitting.
5. **Every task is proved.** Each task has a "Proved by test:" line. Choose the test type from [testing-strategy.md](../04-guides/testing-strategy.md). If no automated test is possible, write `manual — <what to check> (why no automated test)`. Each task lists the acceptance criteria it covers (`Covers: AC-N`), and the plan's coverage table must cover every AC in the spec.
6. **Blocked tasks wait.** If a task depends on an `open` question, list it under "Blocked by" and stop at that task until it is decided.
7. **Review before commit.** Claude Code implements one task, runs its test and the full test suite, ticks it in the plan, checks [review-checklist.md](../04-guides/review-checklist.md), and stops. The product owner reviews with the checklist's "For the product owner" part. Claude Code commits (code, tick and doc updates together) only after approval, then shows the next task and waits for confirmation.
8. **Spec changed → re-check the plan.** When the spec's content changes after the plan is written, re-check the plan's tasks and coverage table, and update its "Spec `updated` date used", in the same change.
9. **Plan must change → ask first.** If a task must be added, split or changed, or needs work that its "Change" line does not cover, Claude Code stops and shows the change to the plan. After the product owner approves it, the plan is updated in the current task's commit. A committed task is never reopened: see "Change during the build" in [workflow.md](../04-guides/workflow.md).
10. **Large plans are written in parts.** A plan with 5 tasks or fewer is written in one session. For a larger one, the first session writes the outline: the approach, every task's title, "Change" and "Covers" lines, the coverage table, and the parts in "Writing progress". Each later session writes the details of one part: 2–5 related tasks. If a part changes something already written, that is corrected in the same session. The last session also checks the whole plan. Nothing is committed until the product owner approves the whole plan.

## Status

| Status | Meaning |
|---|---|
| `draft` | Being written or reviewed |
| `approved` | Product owner approved. Coding may start |
| `in-progress` | At least one task is committed |
| `done` | All tasks committed. Spec status updated |

## Plans

| Feature | Plan | Spec | Status |
|---|---|---|---|
| | | | |
