Start the next task of the plan for: $ARGUMENTS

1. Read `CLAUDE.md`, `docs/04-guides/workflow.md`, the plan `docs/06-plans/<name>.md` and its whole spec `docs/01-features/<name>.md`.
2. If the plan's status is not `approved` or `in-progress`, or the current branch is not `feature/<name>` (for a change to a done feature: its `change/<short-title>` branch), stop and tell me.
   If there are uncommitted changes, stop and show them to me: the last task may still be waiting for review. Do not start another task before they are committed.
3. If the spec's `updated` date is later than the plan's "Spec `updated` date used", stop and tell me: the plan must be re-checked first (rule 8 in `docs/06-plans/README.md`).
4. Find the first unticked task. Check `docs/00-product/open-questions.md` itself, not only the plan's "Blocked by". If a question that is still `open` blocks the task, stop and tell me.
5. Load the task's context. Change nothing yet. Read what applies:
   - the files this task will probably change (find them in the code), the code they depend on, and their existing tests;
   - the ADRs linked in the plan that affect this task;
   - the docs that CLAUDE.md rule 13 names for this task, and `docs/04-guides/coding-standards.md`;
   - for a task with a screen: its wireframe and the current page;
   - for new text: the related entries in the UI text files, in every UI language (their place: `docs/04-guides/coding-standards.md`).
6. Show me the task (title, change, test, ACs it covers), a short list of what you read, the files you expect to change, how you will build it in a few lines, and anything that is missing or does not match the plan. Then wait. Do not start before I confirm.
7. Implement only this task (CLAUDE.md rules 9 and 13). If the plan must change, follow rule 9 in `docs/06-plans/README.md`. Run its test and the full test suite, tick the task, update the AC status in the coverage table and the plan's `updated` date.
   If the plan is still `approved`, set the spec and plan to `in-progress`. If this is the last task, follow step 4 of `docs/04-guides/workflow.md` instead.
   Then check `docs/04-guides/review-checklist.md`.
8. Stop and report: what changed, every file created, changed or deleted (from git), the test result, and the review checklist report ("How to use", step 3). Do NOT commit and do NOT start the next task.
9. After I approve: commit the code, the tick and the doc updates together, with the task's commit message. Then show me the next task and wait, as in steps 4–6. If this was the last task, follow step 5 of `docs/04-guides/workflow.md`.
