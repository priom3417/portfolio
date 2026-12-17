---
feature: <name>
status: draft
priority: MVP
updated: YYYY-MM-DD
---

# <Feature name>

## Summary
<!-- One paragraph: what it does and why it matters -->

## User stories
- As a <user>, I want to <action>, so that <benefit>.

## Requirements
### Must have
- 
### Nice to have
- 

## User flow
1. 

## Business rules & edge cases
<!-- Limits, permissions, validation, what happens when X fails -->
- 

## Data
<!-- Tables/fields this feature reads or writes. Link to data-model.md -->

## API / interfaces
<!-- Endpoints, events, background jobs -->

## UI
<!-- One block per screen this feature adds or changes. Delete this section if the feature has no UI.
     Every new screen or layout change needs an HTML wireframe: rules in docs/07-design/README.md.
     Do not choose colors or fonts here: they are in docs/07-design/visual-design.md.
     A new menu item or page also goes into docs/07-design/information-architecture.md in the same change.
     If something is undecided, add it to docs/00-product/open-questions.md and ask.
     Use the exact terms from glossary.md in names and UI text. -->

### <Screen name>
- **Surface:** <one of the surfaces in overview.md §4>
- **Entry points:** <menu item, button or link that opens this screen>
- **Purpose:** <what the user does here, in one sentence>
- **Content & components:** <what is shown and in what order, e.g. list, status badge, filters, actions>
- **States:**
  - Loading: <what the user sees>
  - Empty: <what the user sees, and what they can do next>
  - Error: <what the user sees, and how to recover>
  - Other: <e.g. progress, partial results, success; delete if none>
- **Mobile:** <what changes on small screens>
- **Key UI text:** <important labels, messages and buttons, in English; translations go into the UI text files>
- **Mockup:** <link to the wireframe in docs/07-design/mockups/, or "not needed" if no screen is new and no layout changes>

## Acceptance criteria
- [ ] **AC-1** — <testable statement>
- [ ] **AC-2** — <testable statement>
<!-- Write each criterion so it can be verified. IDs are permanent: never change or reuse an ID.
     To drop a criterion, strike it through (~~AC-3~~). Never delete it.
     Tick an AC here only when the feature is `done`. Progress during the build is tracked in the plan's coverage table. -->

## Code locations
<!-- Fill in once built: where does this feature live in the codebase? -->
- 

## Open questions
- 
