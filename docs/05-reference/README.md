---
doc: reference-index
status: draft
updated: YYYY-MM-DD
---

# Reference Data

> **Purpose:** Domain data only: lists, mappings, source lists and scoring rules. The product owner verifies all of it.

## What belongs here

| Belongs here | Does not belong here |
|---|---|
| Domain data: lists, mappings, source lists, scoring factors | Requirements and business rules → [overview.md](../00-product/overview.md) or a [feature spec](../01-features/README.md) |
| Values the product owner must verify | Technical decisions → [ADRs](../03-decisions/README.md) |
| | Undecided questions → [open-questions.md](../00-product/open-questions.md) |

Feature specs link to these files. They do not copy the data.

New file: copy [_template.md](_template.md) for a list or mapping, or [calculation_template.md](calculation_template.md) for a score or another calculation.

## Files

| File | Contents | Used by | Status |
|---|---|---|---|
| | | | |

## Verification rules

| Status | Meaning |
|---|---|
| `draft` | Structure only, or data not yet checked. **Do not use in code.** |
| `verified` | The product owner has checked the data. Safe to use. |

- Only the product owner changes a file's status to `verified`.
- Claude Code never adds, guesses or changes data here. If data is missing, mark it `<!-- TODO: decide -->` and ask.
- When data changes, update the file's `updated` date.
