---
doc: review-checklist
status: draft
updated: 2026-12-17
---

# Review Checklist

> **Purpose:** A yes/no checklist for reviewing the diff of one plan task before it is committed.

## How to use

1. Use this after each task in a plan ([workflow step 3](workflow.md)).
2. Claude Code checks every item in the sections from Scope to Docs, before stopping. Every item must be **Yes** or **N/A**. A **No** is fixed first. If it cannot be fixed inside the task, Claude Code reports it, and there is no commit until the product owner decides.
3. Claude Code does not list all the answers. It reports:
   - how many items are Yes, N/A and No, and every No with its reason
   - each item under Product rules and Data safety & privacy that applies to this task, and how it was checked (e.g. the test name)
   - what the product owner should look at, and how to open it
4. The product owner answers only the questions in [For the product owner](#for-the-product-owner). Any **No** → changes requested, no commit.

## For the product owner

- [ ] Does the change do what the task says, and nothing else?
- [ ] Does the report show that the task's test and the full test suite pass?
- [ ] If there is a screen: did you open it, and does it match the wireframe, on desktop and mobile, and for the Public Website in light and dark mode?
- [ ] Do you agree with everything the report asks you to look at?
- [ ] If the spec or another doc changed, do you agree with the new text?

## Scope

- [ ] Does the change do only the work of this task in the plan? ([plan rule 4](../06-plans/README.md#rules))
- [ ] Are all changed files part of this task (listed in the plan's "Files to create / change", or a doc update the [workflow](workflow.md) asks for)?
- [ ] Is everything in the change backed by the approved spec, with no new requirements? ([plan rule 3](../06-plans/README.md#rules), CLAUDE.md rule 5)
- [ ] Is the task free of any dependency on an `open` question? ([plan rule 6](../06-plans/README.md#rules), [open-questions.md](../00-product/open-questions.md))
- [ ] Does every screen in the change match the spec's `## UI` section and its approved wireframe? ([design rules](../07-design/README.md#rules))

## Product rules

From [CLAUDE.md](../../CLAUDE.md) "Non-negotiable product rules", in the same order.

- [ ] Is the change free of visitor accounts and payments? ([overview §7](../00-product/overview.md#7-product-boundaries--what-we-will-not-do))
- [ ] Can the Admin change all content in the Admin Portal without a deployment, with only fixed interface text in the code? ([overview §5.10](../00-product/overview.md#510-admin-portal))
- [ ] Does every public page in the change have a clear call to action, also when it is empty? Only a call to action to a page that is not built yet may be missing, as the [roadmap](../00-product/roadmap.md#roadmap) says. ([overview §1](../00-product/overview.md#1-core-concept--never-lose-this))
- [ ] Is all text in English, with no support for other languages? ([overview §1](../00-product/overview.md#1-core-concept--never-lose-this))
- [ ] Do the hidden details of a Confidential Project stay out of every page, API response, file link, cache and email? ([overview §5.2](../00-product/overview.md#52-projects-and-case-studies))
- [ ] Does every new public text, also alt text and URLs, pass the Client Name Check? ([overview §5.10](../00-product/overview.md#510-admin-portal))
- [ ] Is there still only one Admin, with two-factor authentication that cannot be turned off in the Admin Portal? ([overview §5.10](../00-product/overview.md#510-admin-portal))
- [ ] Does the change add no tracking that needs a cookie banner, and load external content only after the Visitor asks for it? ([overview §1](../00-product/overview.md#1-core-concept--never-lose-this), [§5.6](../00-product/overview.md#56-call-booking))
- [ ] Are capabilities that are not released completely hidden? ([overview §9](../00-product/overview.md#9-release-scope))
- [ ] Are all values that the Admin can change read from settings, never hard-coded? ([settings-registry.md](../02-architecture/settings-registry.md))

## Naming

- [ ] Do code, UI text and docs use the exact terms from [glossary.md](../00-product/glossary.md)?
- [ ] If a glossary code name was confirmed or changed, is [glossary.md](../00-product/glossary.md) updated?

## Data safety & privacy

- [ ] Can only the logged-in Admin open stored personal data, and does everything that is not public give 404? ([security-privacy.md](../02-architecture/security-privacy.md#access--data-isolation))
- [ ] Are uploaded files in private storage, with no direct public path? ([architecture: File storage](../02-architecture/overview.md#file-storage))
- [ ] Is the change free of committed secrets and real client names, with config coming from `.env`? ([coding-standards.md](coding-standards.md))
- [ ] Is personal data used only for the purposes named on the Privacy page, and is new personal data in the [inventory](../02-architecture/security-privacy.md#personal-data-inventory)?
- [ ] Does each outside service receive only the data that is allowed? ([security-privacy: Third-party services](../02-architecture/security-privacy.md#third-party-services))
- [ ] Do logs, alerts and background jobs contain only what is allowed? ([security-privacy: Logs](../02-architecture/security-privacy.md#logs-and-ip-addresses))

## Tests

Test types and product rule tests: [testing-strategy.md](testing-strategy.md).

- [ ] Does the test named in the task's "Proved by test" exist? If it is `manual`, was the check done and the reason written? ([plan rule 5](../06-plans/README.md#rules))
- [ ] Does that test pass?
- [ ] Do all existing tests still pass?
- [ ] Does the task's `Covers:` line match the test, and is the plan's coverage table updated? ([testing-strategy.md](testing-strategy.md#principles))

## Code quality

- [ ] Does the change follow [coding-standards.md](coding-standards.md), incl. its [code structure](coding-standards.md#code-structure)?
- [ ] Are database changes made only through migrations? ([coding-standards.md](coding-standards.md))
- [ ] If a table was added or changed, does [data-model.md](../02-architecture/data-model.md) match it?
- [ ] If the API changed, does it follow [api-conventions.md](../02-architecture/api-conventions.md), and is the API documentation updated?
- [ ] Were the style and static checks run, and do they pass?
- [ ] Does the change follow the [error handling](coding-standards.md#error-handling) rules?

## Docs

- [ ] Is the task ticked in the plan, with the plan's `updated` date changed? ([plan template](../06-plans/_template.md))
- [ ] If this is the first or last task, are the statuses updated, also in the index tables? ([workflow.md](workflow.md))
- [ ] If the change alters how a feature behaves, is its spec updated in the same change (CLAUDE.md rule 2), and the plan re-checked ([plan rule 8](../06-plans/README.md#rules))?
- [ ] If a significant technical choice was made, is there an ADR in [03-decisions](../03-decisions/README.md)? (CLAUDE.md rule 4)
- [ ] If a new undecided point came up, is it added to [open-questions.md](../00-product/open-questions.md)?

## Review result

Copy this into the task review:

| Task | Result (approved / changes requested) | Notes |
|---|---|---|
| T<N> — <short title> | | |
