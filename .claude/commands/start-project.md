Set up this project's documents from the product overview. $ARGUMENTS

This runs once per project, in stages. Progress is in `docs/project-start.md`.

**Rules for every stage**
- Never invent a requirement, a business rule, a price, a limit or a technology choice. Ask me, or add it to `docs/00-product/open-questions.md` as `open`. You may recommend an option, but I decide.
- Create each document by copying its `_template` file to the final name in the same folder. Never change or delete the template. Replace `{{PROJECT_NAME}}`, fill in the `<…>` parts, and delete the help comments and every row, section and link that does not apply.
- Write each product rule in full in one place only, usually `overview.md`. Other documents give a short form and a link.
- Set `updated` to today's date in every file you create or change.
- Write the documents in English. Reply to me in the chat language named in `CLAUDE_template.md`.
- Never use anything in an `archive/` folder.
- Do NOT write any application code.

**Steps**

1. Read `docs/project-start.md`, `docs/04-guides/workflow.md` and `CLAUDE.md` (`CLAUDE_template.md` if it does not exist yet). If there are uncommitted changes other than `docs/00-product/overview.md`, stop and show them to me: the last stage may still be waiting for review.
2. If `docs/00-product/overview.md` does not exist, stop and tell me to write it: run `/write-overview` on my idea file, or write it from `overview_template.md` (`START-HERE.md`, step 3).
3. Find the first unticked stage. If it is S1, create the branch `docs/project-start` from `main`. For a later stage, if that is not the current branch, stop and tell me.
4. Read the overview, the documents already made, and the templates of this stage. Ask me what you need for this stage in rounds, before you write any file of this stage:
   - Each round is one list of at most 8 questions, the most important first, each one short and specific. Give your recommended answer next to a question when you have one, so I can reply "ok". Wait for my answers.
   - After each round, check my answers: does something stay unclear, did a new question come up, or does an answer conflict with the overview or a document already made (say which two points conflict)? If so, ask the next round about only that.
   - "I don't know yet" is a valid answer: add it to `docs/00-product/open-questions.md` as `open` (it is created in S2; before that, keep it for S2), and do not ask about it again.
   - Stop asking only when nothing is unclear and no conflict is left. Say so, and then start step 5.
   - If a real conflict or a new question appears while writing, stop writing, ask me, and continue after my answer.
5. Do only this stage:
   - **S1 — Product overview.** Put my text into the structure of `overview_template.md`. Keep my meaning: do not add, remove or soften a rule. List separately every point that is missing, unclear or in conflict with another point.
   - **S2 — Project guide and terms.** Create `open-questions.md` first, with every point left open in S1. Then `glossary.md`, with every domain term in the overview. Suggest which optional documents this project needs, and fill in the table in `docs/project-start.md` after I decide. Then `CLAUDE.md`, with the most important rules of overview §1 and §7 as its non-negotiable rules.
   - **S3 — Technology.** Go through the tech stack table in `02-architecture/overview_template.md`. Leave out the layers this product does not need. For each layer that is decided, or that I decide now, write an ADR with the options and their costs. A layer that can wait becomes an open question. Check current versions and prices before you name them.
   - **S4 — Data, access and rules.** Create `data-model.md` (no tables yet), `security-privacy.md`, and each optional architecture document marked "yes".
   - **S5 — Guides.** Create the three guides for the chosen technology. Every non-negotiable rule in `CLAUDE.md` gets an item in `review-checklist.md` and a row in the "Product rule tests" table of `testing-strategy.md`.
   - **S6 — Reference data and design.** Create a `draft` file for each list or mapping the product depends on, with structure only: I provide or verify the data. Create the design documents marked "yes". Wireframes are made later, with the feature specs.
   - **S7a — Roadmap.** Create `roadmap.md` from `roadmap_template.md`. Split the release scope of the overview into features: one feature = one spec = one plan. Go through the template's "Foundations" and "Launch" features with me: keep only what this product needs, and ask me when it is not clear. Give each feature a number, a name, a size (S, M or L; split anything larger) and what it needs. Order them by what needs what. The first feature is always `project-setup`. List the work outside this repository that a feature depends on. Show me a table of every capability of the overview and the feature (or "Later") that holds it: no capability may be missing. Do not run the final check of S7b here.
   - **S7b — Final check.** Check the documents outside the templates, and write nothing new except fixes: no `{{…}}`, no unfilled `<…>`, no broken link, every `TODO: decide` has an open question, every non-negotiable rule in `CLAUDE.md` has a checklist item and a test row, the same rule is not written in two places, and every feature in `roadmap.md` has the right `Needs`. List every problem you found and the fix you suggest, and fix only what I approve. This stage should start in a new session, so that the check is made with a clear context.
6. Stop and report: which files are new or changed, what I should check, and the questions still open. Do NOT commit and do NOT start the next stage.
7. After I approve: set the documents whose template says so to `approved`, and this stage's ADRs to `accepted`. Tick the stage in `docs/project-start.md`, commit everything together (e.g. `Add the product overview`), and show me the next stage. Wait for me to confirm it. For S7b, also set `docs/project-start.md` to `done` in that commit.
8. After S7b is committed, open a pull request to `main` when I ask. When it is merged, the next step is `/new-feature project-setup`.
