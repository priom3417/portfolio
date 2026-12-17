# Start Here

A template for a new SaaS project that is built with Claude Code, one approved step at a time. It contains the workflow, the documents and the commands. It contains no application code and no technology choice: you decide those for each project.

## Start a new project

1. In a WSL2 terminal, copy the template and open the copy. Keep the project in the WSL2 file system: a Windows drive is much slower.
   ```bash
   cp -r --no-preserve=mode "/mnt/f/My SAAS/template" ~/<ProjectName>
   cd ~/<ProjectName>
   git init -b main && git add . && git commit -m "Add the project template"
   ```
2. Create an empty private repository on GitHub, then connect it. The commands need `origin/main`:
   ```bash
   git remote add origin <repository address>
   git push -u origin main
   ```
3. Write your idea, then let Claude write the product overview:
   ```bash
   cp docs/00-product/idea_template.md docs/00-product/idea.md
   ```
   Write your SaaS idea in `idea.md` (any language, rough notes are fine; any other `.md` file works too). Open Claude Code and run `/write-overview` (or `/write-overview path/to/file.md`). Claude works in small parts (facts and core concept, problem and users, surfaces, one part per capability, revenue, boundaries and metrics, release scope), and does one part per run, asking questions round after round until it is clear. Everything is saved in your idea file, so open a NEW session and run `/write-overview` again for each next part. The last run writes `docs/00-product/overview.md`. It never guesses: what you have not decided becomes a deferred decision. Review `overview.md`.
   (If you prefer, you can still write `overview.md` yourself from `overview_template.md`.)
4. In the same folder run `/start-project`. It writes the other documents from your overview, in stages. You review and approve each stage. To continue later, run it again.
5. After the last stage, build the features one by one:

| Command | What you get | You then |
|---|---|---|
| `/new-feature <name>` | A feature spec, with wireframes | Review and approve |
| `/new-plan <name>` | A plan of small tasks. With more than 5 tasks, one part per session | Run it again in a new session until every part is written, then review and approve the whole plan |
| `/next-task <name>` | One task, built and tested | Review and approve. Run it again in a new session, or confirm the next task |

The full process is in [workflow.md](docs/04-guides/workflow.md).

## Two kinds of files

| Kind | File name | What to do |
|---|---|---|
| Ready | e.g. `workflow.md`, the `README.md` index files | Use as they are. Claude adds rows to the index tables |
| Template, one document per project | `<document>_template.md` | Copied once to `<document>.md`, in the same folder |
| Template, many documents per project | `_template.md` | Copied for every new spec, plan, decision or reference file |

Never fill in a template itself. Always fill in the copy.

Not every project needs every document, e.g. a product without AI needs no `ai-guidelines.md`. `/start-project` suggests which ones to use, and you decide. The template stays, so you can add the document later.

## Marks inside the templates

| Mark | Meaning |
|---|---|
| `{{PROJECT_NAME}}` | Replaced with the product's name |
| `<text in angle brackets>` | Fill in |
| `<!-- comment -->` | Help for the person filling it in. Delete it when done |
| `<!-- TODO: decide -->` | Not decided. It also gets a row in `open-questions.md` |

Links inside a template point to the final file names, so some of them open only after the project is set up.

## What is where

| Folder | Contents |
|---|---|
| `.claude/commands/` | The five commands |
| `docs/00-product/` | What the product is: overview, glossary, roadmap, open questions |
| `docs/01-features/` | One spec per feature |
| `docs/02-architecture/` | How it is built: technology, data, settings, plans, security, AI |
| `docs/03-decisions/` | Why each technical decision was made |
| `docs/04-guides/` | How we work: workflow, coding, testing, review |
| `docs/05-reference/` | Lists and data you have checked |
| `docs/06-plans/` | One plan per feature |
| `docs/07-design/` | Menus, colors, wireframes |
