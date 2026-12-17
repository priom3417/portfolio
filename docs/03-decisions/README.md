# Architecture Decision Records (ADR)

Record every significant technical decision so future-you (and Claude) know *why*.
File name: `NNNN-short-title.md` (e.g. `0001-backend-framework.md`). Copy `_template.md`.

| # | Decision | Status |
|---|---|---|
| [0001](0001-separate-website-and-backend.md) | Separate website and backend: Next.js and Laravel | accepted |
| [0002](0002-admin-portal-and-login.md) | Admin Portal and login with Filament | accepted |
| [0003](0003-postgresql-database.md) | PostgreSQL as the database | accepted |
| [0004](0004-redis-cache-and-queue.md) | Redis for cache, limits and background jobs | accepted |
| [0005](0005-hosting-and-deployment.md) | Hosting on one Hetzner server with Docker Compose | accepted |
| [0006](0006-file-storage.md) | Uploaded files on the server's private disk | accepted |
| [0007](0007-backups.md) | Daily encrypted backups in Cloudflare R2 | accepted |
| [0008](0008-email-with-resend.md) | Emails with Resend | accepted |
| [0009](0009-umami-analytics.md) | Visit numbers with our own Umami | accepted |
| [0010](0010-spam-protection.md) | Protection against bots with ALTCHA | accepted |
| [0011](0011-error-and-uptime-alerts.md) | Error alerts by our own email, uptime by UptimeRobot | accepted |
| [0012](0012-call-booking-with-calcom.md) | Call booking with Cal.com | accepted |
| [0013](0013-repository-development-and-testing.md) | One repository, local development, tests and CI | accepted |
| [0014](0014-settings-storage.md) | Settings in our own database table | accepted |
