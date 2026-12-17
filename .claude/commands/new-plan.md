Write the implementation plan for: $ARGUMENTS

1. Read `CLAUDE.md`, `docs/04-guides/workflow.md`, `docs/06-plans/README.md` (plan rules), `docs/04-guides/testing-strategy.md`, the whole spec `docs/01-features/<name>.md`, and the plan `docs/06-plans/<name>.md` if it exists.
2. If the spec's status is not `approved`, or the current branch is not `feature/<name>` (for a change to a done feature: its `change/<short-title>` branch), stop and tell me. If the plan exists and is not `draft`, stop and tell me, unless this is a change to a done feature.
   Uncommitted changes from earlier sessions of this plan are expected. If there are any others, stop and show them to me.
3. Tell me what this session will write:
   - no plan yet: the outline, or the whole plan if it has 5 tasks or fewer (plan rule 10);
   - "Writing progress" has a part that is `not written`: the first such part;
   - every part is `written`: go to step 8.
   If the spec's `updated` date is later than the plan's "Spec `updated` date used", first re-check what is already written (plan rule 8).
4. Read the matching docs in CLAUDE.md rule 13 for what this session writes, and the existing code it builds on.
5. Check `docs/00-product/open-questions.md`, then follow "Questions before writing" in `docs/04-guides/workflow.md`. Repeat the rounds until nothing is unclear. Do not write before I confirm your summary.
6. Write only what step 3 says, following the rules in `docs/06-plans/README.md`. For a new plan, copy `docs/06-plans/_template.md` and add a row to the "Plans" table of `docs/06-plans/README.md`. Every AC in the spec must be in the coverage table. List every question I left for later under "Blocked by", with the tasks it blocks. Do not add anything that is not in the spec.
   If the feature adds or changes tables, update `docs/02-architecture/data-model.md` too. If the plan makes a significant technical choice, write its ADR in `docs/03-decisions/` as `proposed`, and add it to the table in its `README.md`. I review both with the plan.
   Do NOT write any code yet.
7. If the plan has "Writing progress", mark this part `written` and add what the next session must know. If a part is still `not written`, stop: tell me what was written and what comes next, and ask me to run `/new-plan <name>` in a new session. Do NOT commit.
8. When everything is written, check the whole plan: every AC is covered, every task is complete, the order works, and no tasks overlap or conflict. Fix what you find, then show me the plan for review.
9. After I approve: delete "Writing progress", set the plan to `approved`, in the plan and in the "Plans" table, and its ADRs to `accepted`, then commit everything together.
