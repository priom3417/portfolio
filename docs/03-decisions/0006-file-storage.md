# 0006: Uploaded files on the server's private disk

- **Date:** 2026-12-17
- **Status:** accepted

## Context
The admin uploads images and the CV. When a project becomes confidential, direct links to its hidden images must stop working immediately ([overview §5.2](../00-product/overview.md#52-projects-and-case-studies)).

## Options considered
1. **Private disk on the server, files sent by Laravel.** Free. Laravel checks every request, so access ends immediately. Cost: the server does the work of sending files, and its disk limits the space.
2. **Cloudflare R2 with public links.** 10 GB free, fast worldwide. Cost: copies in the CDN must be cleared separately, and a missed copy would show confidential content.

## Decision
Option 1. No uploaded file has a direct public path.

## Consequences
- Laravel answers with 404 for a file that is not public at that moment.
- Files of projects must not be cached by browsers or by Next.js in a way that keeps a hidden image available. The exact caching is part of the plan of each feature with images.
- The files are part of the daily [backup](0007-backups.md).
- Laravel's file storage layer is used everywhere, so that a later move to another storage needs little change.
