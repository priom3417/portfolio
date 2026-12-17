---
doc: settings-registry
status: draft
updated: YYYY-MM-DD
---

<!-- Copy to settings-registry.md. -->

# Settings Registry

> **Purpose:** The only list of values that the admin or the user can change: each value's key, default, who can change it and its rules.

## Rules

1. Never hard-code these values. ([CLAUDE.md](../../CLAUDE.md))
2. Defaults live only in this file. Other docs name the setting and link here; they never repeat its default.
3. To add a setting, add it to this file first, then write the code.
4. How code reads settings (service, cache, storage): <!-- TODO: decide via ADR -->

Keys marked *(proposed)* are not final yet. Confirm them when the related feature is built.

## Admin settings

| Key | Meaning | Default | Allowed values / validation | Source | Used by |
|---|---|---|---|---|---|
| `<key>` *(proposed)* | | | | <link to the overview section> | <features> |

## User settings

| Key | Meaning | Default | Allowed values / validation | Who can change | Source | Used by |
|---|---|---|---|---|---|---|
| `<key>` *(proposed)* | | | | User | | |

## Fixed values (not settings)

These values cannot be changed by the admin or the user.

| Value | Fixed at | Source |
|---|---|---|
| Currency | | [overview](../00-product/overview.md) (header table) |
| Time zone | | |

## Not decided yet

Values that may or may not become settings.

| Value | Question |
|---|---|
| | |

## Interactions between settings

<!-- For each setting ask: When does a change take effect: at once, or only for new work? What happens to existing data?
     What if the admin's new limit makes a user's own setting invalid? Undecided → open question. -->

| Settings | Rule or question |
|---|---|
| | |

Plan limits and credits are not settings in this file. They are in [feature-access.md](feature-access.md).
