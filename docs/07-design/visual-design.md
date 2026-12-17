---
doc: visual-design
status: approved
updated: 2026-12-17
---

# Visual Design

The look of every Priom Bhowmik Portfolio surface. Exception: the Admin Portal keeps the default look of Filament, and uses only our primary color and the number and date formats below.

## Logo
There is no separate logo. The name "Priom Bhowmik" is shown as text in the primary color. The icon in the browser tab is "PB".

## Colors

| Use | Light | Dark |
|---|---|---|
| Primary: main buttons, links, active menu item, focus outline | `#2563EB` | `#60A5FA` |
| Text on a primary button | `#FFFFFF` | `#020617` |
| Primary, hover: main buttons and links | `#1D4ED8` | `#93C5FD` |
| Primary, soft: background of the active menu item | `#DBEAFE` | `#172554` |
| Text on the soft primary color | `#1D4ED8` | `#93C5FD` |
| Text | `#0F172A` | `#F1F5F9` |
| Secondary text, e.g. dates, hints | `#475569` | `#94A3B8` |
| Page background, header | `#FFFFFF` | `#020617` |
| Cards, footer, menus | `#F8FAFC` | `#0F172A` |
| Borders of cards and dividers | `#E2E8F0` | `#1E293B` |
| Borders of form fields and secondary buttons | `#64748B` | `#64748B` |

| Status | Light: text / background | Dark: text / background | Examples on the Public Website |
|---|---|---|---|
| Positive | `#166534` / `#DCFCE7` | `#86EFAC` / `#052E16` | "Available for work"; Product Status Live *(v0.2)* |
| Caution | `#92400E` / `#FEF3C7` | `#FCD34D` / `#451A03` | Product Status Beta *(v0.2)* |
| Negative | `#991B1B` / `#FEE2E2` | `#FCA5A5` / `#450A0A` | Form errors |
| Neutral | `#334155` / `#E2E8F0` | `#CBD5E1` / `#334155` | "Confidential"; Product Status Building *(v0.2)* |

- Status colors are used for nothing else, except: Negative for form errors and Delete buttons, and Positive for success messages. The primary color never shows a status.
- A status always has a text label, never color alone.
- Contrast: every text color above has at least 4.5:1 on its background, and the borders of form fields at least 3:1. Check it again when a color changes.

## Font

| Use | Font |
|---|---|
| All text | Inter |
| Code | JetBrains Mono |

The Public Website sends the font files from our own server. The browser never loads a font from another company.

## Numbers, dates and money

| | Format |
|---|---|
| Digits | 0–9, with a comma for thousands: `1,500` |
| Date | `17 Dec 2026` |
| Period, e.g. of an Experience | `Jan 2022 – Present` |
| Time in the Admin Portal | 24 hours: `14:30` |
| Money | `$1,500`, whole dollars |

- Time zone in the Admin Portal: the time zone of the Admin ([settings-registry.md](../02-architecture/settings-registry.md#fixed-values-not-settings)).
- Never changed: email addresses, links, what the Visitor typed.

## Light / dark mode
Both, on the Public Website. The switch in the header has three choices: System, Light and Dark. System is the default and follows the Visitor's device. The choice is kept only in the Visitor's own browser, is never sent to us and is never used for tracking.

## Navigation

| Surface | Desktop | Mobile |
|---|---|---|
| Public Website | Menu in the header | Menu behind a ☰ button; "Hire me" stays visible |
| Admin Portal | Sidebar (Filament) | Sidebar behind a menu button (Filament) |

Menu items: [information-architecture.md](information-architecture.md).

## Breakpoints
The defaults of Tailwind CSS. Designed for the phone first.

| Width | What changes |
|---|---|
| Below 768 px | One column |
| From 768 px | Cards in two columns |
| From 1024 px | Cards in up to three columns; the full menu is in the header in place of the ☰ button |
