---
doc: open-questions
status: draft
updated: YYYY-MM-DD
---

<!-- Copy to open-questions.md. -->

# Open Questions

> **Purpose:** Every question that is still `open`, so Claude Code never assumes an answer.

## Questions

| # | Question | Source | Blocks | Decide by | Status | Decision / Link |
|---|---|---|---|---|---|---|
| <N> | <One question, with an example if it helps> | <link to the exact section> | <features or documents> | <value from the table below> | open | — |

**Decide by** values:

| Value | Meaning |
|---|---|
| Before MVP | Needed before MVP coding (or launch) can finish |
| During feature spec | Decide while writing the related feature spec in [01-features](../01-features/README.md) |
| Post-MVP | Not needed for MVP (v0.1). See [roadmap.md](roadmap.md) |

## How to use

**Add a question**
1. Add a row at the bottom with the **Next number** below, then raise it by one.
   Never reuse or renumber a number.
2. Link the exact source section. Set Status to `open`.

Next number: **1**

**Record a decision**
1. Write the decision where it belongs:
   - Technical choice → an ADR in [03-decisions](../03-decisions/README.md).
   - Product or feature rule → the feature spec, or [overview.md](overview.md).
2. Update the source document so it no longer says "not decided".
3. Delete the row, and remove every link to this question in other docs.
   If only a part is decided, keep the row and write that part under "Decision / Link".
4. Name the question in the commit message (e.g. `Decide #12: ...`), so git keeps the history.

**For Claude Code**
- Never assume an answer to an `open` question. Ask the product owner.
- If you find a new undecided point while working, add it here and ask.
