# 0005: Hosting on one Hetzner server with Docker Compose

- **Date:** 2026-12-17
- **Status:** accepted

## Context
The website, the backend, the database, Redis and Umami need a place to run. The site must be cheap to run, and the caches of confidential content must be under our control.

## Options considered
**Where**
1. **One Hetzner server, 4 GB RAM:** about €6 per month. This price comes from third-party pages; the official page could not be opened on 2026-12-17. The same pages report that cheap plans are sometimes sold out.
2. **One DigitalOcean server, 4 GB RAM:** $24 per month.
3. **Vercel for the website, plus a server for the backend:** Vercel Pro is $20 per month on top of the server. The free Hobby plan is only for "personal or non-commercial use", which does not fit a site that shows services and prices.

**How it is managed**
1. **Docker Compose with deployment from GitHub Actions:** no extra cost, and easy to move to another provider. Cost: server updates and security are our own work.
2. **Ploi:** the free plan allows 1 site and 5 deployments per month, which is too little. Basic is $10 per month.
3. **Laravel Forge:** from $12 per month.

## Decision
One Hetzner server with 4 GB RAM, managed with Docker Compose. GitHub Actions builds the images and deploys them. If no suitable Hetzner plan is available, use DigitalOcean with the same setup.

## Consequences
- Everything is on one server: if it fails, the whole site is down until it is restored from the [backup](0007-backups.md). This is accepted for a portfolio.
- The images are built outside the server, so a build does not use the server's memory.
- The database, Redis and Umami's database are not reachable from the internet.
- There is no worldwide CDN. The speed targets of [overview §4](../00-product/overview.md#quality-targets) must be measured on the real server.
- The owner installs the security updates of the server.
- The server is in the EU (Germany or Finland), so that visitor data is stored there ([security-privacy.md](../02-architecture/security-privacy.md#third-party-services)).
- Still open: the [Hetzner plan and exact location (#10) and the web server with HTTPS (#13)](../00-product/open-questions.md).
