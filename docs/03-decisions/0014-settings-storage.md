# 0014: Settings in our own database table

- **Date:** 2026-12-17
- **Status:** accepted

## Context
The Admin changes a few values in the Admin Portal without a deployment, e.g. the notification email address ([settings-registry.md](../02-architecture/settings-registry.md)). The code needs one way to read them.

## Options considered
1. **Our own `settings` table with one settings service.** No extra package. Cost: we write and test the small service ourselves.
2. **A ready-made settings package.** Less code of our own. Cost: one more package that must support every new version of Laravel and Filament, for only four values.
3. **Values in `.env`.** Nothing to build. Cost: every change needs access to the server, which breaks the rule that the Admin controls the content.

## Decision
Option 1. One row per setting, with its key and value. All code reads and changes settings through the service, which checks the values and keeps them in the cache.

## Consequences
- The defaults of the registry are written into the table during setup.
- Saving a setting clears its cache at once. When Redis is down, the service reads from the database.
- Saving a setting that is shown on the Public Website also refreshes the affected pages ([ADR 0001](0001-separate-website-and-backend.md)).
- Settings are part of the daily [backup](0007-backups.md).
