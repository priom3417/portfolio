# Architecture Overview

Priorities: visitor privacy and confidential work first, then speed of the Public Website, low running cost, and easy maintenance by one person.

## Tech stack

| Layer | Choice | Why (link ADR) |
|---|---|---|
| Backend | Laravel 13, PHP 8.5, JSON API | [ADR 0001](../03-decisions/0001-separate-website-and-backend.md) |
| Frontend: Public Website | Next.js 16, TypeScript, Tailwind CSS 4, shadcn/ui, Node.js 24 | [ADR 0001](../03-decisions/0001-separate-website-and-backend.md) |
| Frontend: Admin Portal | Filament 5, inside Laravel | [ADR 0002](../03-decisions/0002-admin-portal-and-login.md) |
| Auth | Filament session login with two-factor authentication, for the Admin only | [ADR 0002](../03-decisions/0002-admin-portal-and-login.md) |
| Database | PostgreSQL 18 | [ADR 0003](../03-decisions/0003-postgresql-database.md) |
| Cache, limits, queue & background jobs | Redis 8, Laravel Queue and scheduler | [ADR 0004](../03-decisions/0004-redis-cache-and-queue.md) |
| Search (Blog, Later) | PostgreSQL text search | [ADR 0003](../03-decisions/0003-postgresql-database.md) |
| File storage | Private disk on the server, files sent by Laravel | [ADR 0006](../03-decisions/0006-file-storage.md) |
| Email | Resend | [ADR 0008](../03-decisions/0008-email-with-resend.md) |
| Visit numbers | Umami on our own server | [ADR 0009](../03-decisions/0009-umami-analytics.md) |
| Protection against bots | ALTCHA, open-source core | [ADR 0010](../03-decisions/0010-spam-protection.md) |
| Error and uptime alerts | Laravel email, UptimeRobot | [ADR 0011](../03-decisions/0011-error-and-uptime-alerts.md) |
| Call booking (v0.2) | Cal.com | [ADR 0012](../03-decisions/0012-call-booking-with-calcom.md) |
| Hosting | One Hetzner server, Docker Compose | [ADR 0005](../03-decisions/0005-hosting-and-deployment.md) |
| Backups | spatie/laravel-backup to Cloudflare R2, kept 30 days | [ADR 0007](../03-decisions/0007-backups.md) |
| Local development | PHP and Node.js on Windows; PostgreSQL and Redis in Docker | [ADR 0013](../03-decisions/0013-repository-development-and-testing.md) |
| Testing, code style & CI | Pest, Pint, Larastan; Vitest, Playwright with axe, Prettier, ESLint; GitHub Actions | [ADR 0013](../03-decisions/0013-repository-development-and-testing.md) |

## System diagram

```mermaid
flowchart LR
  VISITOR[Visitor] --> WEB[Next.js: Public Website]
  ADMIN[Admin] --> APP[Laravel: API and Admin Portal]
  WEB -->|content, forms| APP
  APP -->|refresh pages| WEB
  VISITOR -->|images, CV| APP
  VISITOR -->|visit count| UMAMI[Umami]
  APP -->|visit numbers| UMAMI
  APP --> DB[(PostgreSQL)]
  UMAMI --> DB
  APP --> REDIS[(Redis: cache and queue)]
  APP --> DISK[(Private disk)]
  APP --> RESEND[Resend]
  APP --> R2[Cloudflare R2: backups]
  UPTIME[UptimeRobot] -.->|checks| WEB
  UPTIME -.->|checks| APP
  VISITOR -.->|v0.2, after Show calendar| CAL[Cal.com]
  CAL -.->|v0.2, booking events| APP
```

## Background work

| Work | Started by | Rule |
|---|---|---|
| Refresh the pages of the Public Website | Admin saves content | [§5.10](../00-product/overview.md#510-admin-portal) |
| Notification to the Admin and auto-reply to the Visitor | New contact message | [§5.9](../00-product/overview.md#59-contact) |
| Mark a message whose email failed | Webhook from Resend, or the last failed attempt | [§5.9](../00-product/overview.md#59-contact) |
| Error alert | An error in Laravel or Next.js | [§4](../00-product/overview.md#language-and-notifications) |
| Backup, deletion of old backups, and alert when a backup fails | Every day | [§4](../00-product/overview.md#quality-targets), [ADR 0007](../03-decisions/0007-backups.md) |
| Count call bookings (v0.2) | Webhook from Cal.com | [§5.6](../00-product/overview.md#56-call-booking) |
| Publish scheduled posts and projects (Later) | Scheduled time | [§5.2](../00-product/overview.md#52-projects-and-case-studies), [§5.7](../00-product/overview.md#57-blog) |
| Send a newsletter, and delete unconfirmed addresses (Later) | Admin confirms sending; every day | [§5.8](../00-product/overview.md#58-newsletter) |

## File storage
Private storage for all uploaded files: images and the CV. Laravel sends a file only when its content is public at that moment. **Hidden images of a Confidential Project must never be publicly accessible.**
Personal data inventory and privacy rules: [security-privacy.md](security-privacy.md).

## Repository structure

| Path | What lives there |
|---|---|
| `docs` | Product and technical docs |
| `backend` | Laravel: API and Admin Portal. Created in `project-setup` |
| `frontend` | Next.js: Public Website. Created in `project-setup` |

## External services
- Hetzner — the server
- Resend — sends all emails of the site
- Cloudflare R2 — keeps the encrypted backups
- UptimeRobot — checks that the site is up
- GitHub — code, tests and deployment
- Cal.com — call booking (v0.2)

What data each service may receive: [security-privacy.md: Third-party services](security-privacy.md#third-party-services).
