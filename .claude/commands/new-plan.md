Write the implementation plan for: $ARGUMENTS

1. Read `CLAUDE.md`, `docs/06-plans/README.md` (plan rules), `docs/04-guides/testing-strategy.md` and the spec `docs/01-features/<name>.md`.
2. If the spec's status is not `approved`, stop and tell me. Do not write the plan.
3. Read the matching docs in CLAUDE.md rule 13 for what this feature touches.
4. Check `docs/00-product/open-questions.md`. List every `open` question the spec depends on under "Blocked by", with the tasks it blocks.
5. Copy `docs/06-plans/_template.md` to `docs/06-plans/<name>.md` and fill it in, following the rules in `docs/06-plans/README.md`. Every AC in the spec must be in the coverage table.
   If the feature adds or changes tables, update `docs/02-architecture/data-model.md` too. I review it with the plan.
   If the plan makes a significant technical choice, write its ADR in `docs/03-decisions/` as `proposed`, and add it to the table in its `README.md`. I review it with the plan.
6. Ask me clarifying questions for anything unclear. Do not add anything that is not in the spec.
7. Add a row for the plan in the "Plans" table of `docs/06-plans/README.md`.
8. Do NOT write any code yet.
9. After I approve: set the plan to `approved`, in the plan and in the "Plans" table, and its ADRs to `accepted`, then commit.
