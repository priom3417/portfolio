# 0002: Admin Portal and login with Filament

- **Date:** 2026-12-17
- **Status:** accepted

## Context
The Admin Portal needs lists, forms, drag ordering, a dashboard and a login that always uses two-factor authentication ([overview §5.10](../00-product/overview.md#510-admin-portal)). The speed and accessibility targets do not apply to it.

## Options considered
1. **Filament 5**, inside the Laravel application. Free. Forms, tables, dashboard, and two-factor login with recovery codes are ready-made. Cost: tied to Filament's look and its major upgrades.
2. **Our own admin in Next.js.** Full control of the design. Cost: much more work, and a login system between two applications.

## Decision
Option 1, with Filament's own session login and two-factor authentication by an authenticator app.

## Consequences
- The Admin Portal does not use the JSON API. It runs inside Laravel and shares the same rules and models.
- The product rules that Filament does not cover by default are built and tested by us, e.g. the blocking of failed logins, the automatic logout with a warning, the last 10 logins, and the refusal of a save after a change in another tab.
- Two-factor authentication is always required, with 10 recovery codes.
- Filament 5 supports Laravel 13. A later Laravel upgrade must wait until Filament supports it.
