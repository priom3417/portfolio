Create a new feature spec for: $ARGUMENTS

1. Run `git fetch`. If there are uncommitted changes, or the current branch has commits that are not in `origin/main`, stop and tell me. Otherwise switch to `main` and pull the latest version.
   Then read `CLAUDE.md`, `docs/04-guides/workflow.md`, `docs/00-product/overview.md`, `docs/00-product/glossary.md`, `docs/00-product/open-questions.md`, `docs/00-product/roadmap.md` and `docs/01-features/README.md` for context.
   If a feature in this feature's "Needs" is not ticked in the roadmap, stop and tell me. Otherwise create the branch `feature/<name>` from `main`.
2. Ask me every `open` question about this feature, and follow "Questions before writing" in `docs/04-guides/workflow.md`. Repeat the rounds until nothing is unclear. Do not write before I confirm your summary. Do not invent business rules.
3. Copy `docs/01-features/_template.md` to `docs/01-features/<kebab-case-name>.md` and fill it in. If I left a question for later, list it in the spec's "Open questions". If something new is unclear, stop and ask me.
   Number acceptance criteria as AC-1, AC-2 … and write each one so it can be tested.
   If the feature adds a screen or changes a layout, make an HTML wireframe as `docs/07-design/README.md` says, and link it in the spec's `## UI` section.
4. Add a row for the feature in `docs/01-features/README.md`, and a row for each wireframe in `docs/07-design/mockups/README.md`.
5. Do NOT write any code yet.
6. After I approve: set the spec and its wireframes to `approved`, then commit (`docs/04-guides/workflow.md`, step 1).
