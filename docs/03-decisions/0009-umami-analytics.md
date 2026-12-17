# 0009: Visit numbers with our own Umami

- **Date:** 2026-12-17
- **Status:** accepted

## Context
The site counts visits without a cookie banner ([overview §1](../00-product/overview.md#1-core-concept--never-lose-this)), and the dashboard shows visit numbers from the analytics tool ([overview §5.10](../00-product/overview.md#510-admin-portal)). So the tool needs an API.

## Options considered
1. **Umami on our own server.** Free, has an API, no cookies, and no visitor data goes to another company. Cost: we run and update it.
2. **Umami Cloud Pro.** $20 per month. The free plan has no API.
3. **Plausible Business.** $19 per month. The $9 plan has no API.

## Decision
Option 1, with its own database on the shared PostgreSQL server.

## Consequences
- The Umami script comes from our own server, so it is not external content.
- Laravel reads the numbers through the API. When Umami does not answer, the dashboard shows "Not available", never zero.
- CV downloads and "Visit product" clicks are counted by Laravel, not by Umami.
- Umami's own login must be protected, because it is a second login next to the Admin Portal.
