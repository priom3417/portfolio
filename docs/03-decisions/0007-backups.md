# 0007: Daily encrypted backups in Cloudflare R2

- **Date:** 2026-12-17
- **Status:** accepted

## Context
The database and the uploaded files are backed up every day ([overview §4](../00-product/overview.md#quality-targets)), and a failed backup sends an alert to the admin. All data is on one server, so the backup must be somewhere else.

## Options considered
1. **spatie/laravel-backup to Cloudflare R2.** Free up to 10 GB, then $0.015 per GB each month (rising to $0.0185 in 2027). Encrypted, with a built-in failure notification. Cost: we must test the restore ourselves.
2. **Backups of the hosting provider.** Simple. Cost: a percentage of the server price, kept at the same provider, and less control over how long they are kept.

## Decision
Option 1. A backup runs every day, is encrypted, goes to a private R2 bucket, and is deleted after **30 days**. It contains the site's database, Umami's database and the uploaded files.

## Consequences
- Deleted visitor data stays in backups for at most 30 days. The Privacy page must say so.
- The cleanup rules of the package keep some older backups by default. They must be set so that nothing is older than 30 days.
- The encryption password is also kept outside the server. Without it, no backup can be restored.
- The restore is tested before the MVP launch.
