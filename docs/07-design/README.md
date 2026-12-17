# Design

Product-wide design rules for all surfaces. Each feature's own screens are described in the `## UI` section of its spec in [01-features](../01-features/README.md), with a wireframe.

| File | What it covers | Status |
|---|---|---|
| [information-architecture.md](information-architecture.md) | Menus and pages of each surface | approved |
| [visual-design.md](visual-design.md) | Logo, colors, font, numbers, dates and money, light / dark mode, navigation style, breakpoints | approved |
| [mockups/](mockups/README.md) | HTML wireframes of screens and app shells | — |

## Rules
- **App shell first.** Before the first feature spec with a screen on a surface, Claude makes an app shell wireframe for that surface from [information-architecture.md](information-architecture.md): menu and header, with the language switch and account menu if the surface has them, on desktop and mobile. The product owner approves it. Every feature wireframe on that surface uses it.
- **A wireframe for every new screen or layout change**, approved with the feature spec ([workflow step 1](../04-guides/workflow.md)). A change to text only needs no wireframe.
- **Wireframes are HTML, black and white.** They show layout, the real buttons and menu items, and the states from the spec's `## UI` section. Colors and fonts come from [visual-design.md](visual-design.md) when the screen is built.
- Use the exact terms from [glossary.md](../00-product/glossary.md) in menus, page names and UI text.
- A new menu item or page goes into [information-architecture.md](information-architecture.md) in the same change as the spec that adds it.
- UI library of each surface: [architecture: Tech stack](../02-architecture/overview.md#tech-stack).
