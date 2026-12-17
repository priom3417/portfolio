# 0001: Separate website and backend: Next.js and Laravel

- **Date:** 2026-12-17
- **Status:** accepted

## Context
The product has a Public Website with strict speed targets and an Admin Portal that manages all content ([overview §4](../00-product/overview.md#4-product-surfaces)). The site also has to show the owner's skill as a backend engineer. Are these one application or two?

## Options considered
1. **Next.js website and Laravel API.** A modern frontend, pages built in advance, and an API that is itself proof of skill. Cost: two applications to build, test, deploy and update, and cached pages that must be refreshed after a content change.
2. **One Laravel application with Blade.** Faster to build, one deployment, no page refresh between systems. Cost: no separate API to show, and less choice of ready-made frontend components.

Both are free software.

## Decision
Option 1.

- **Website:** Next.js 16 (App Router), TypeScript, Tailwind CSS 4 and shadcn/ui, on Node.js 24 LTS.
- **Backend:** Laravel 13 on PHP 8.5, with a JSON API.
- Laravel holds all data and rules: content, messages, emails, files, and the client name check. Next.js only shows pages and has no database access.
- Next.js keeps built pages. When content is saved, Laravel asks Next.js to rebuild the affected pages. A failed request is tried again, as [overview §5.10](../00-product/overview.md#510-admin-portal) asks.

## Consequences
- The API never sends hidden fields, such as the client name of a Confidential Project. Next.js must not receive them and then hide them.
- When a project becomes confidential, its page, image and old-link caches must be cleared immediately, including the image cache of Next.js. Each plan that shows project data must cover this.
- Support ends: Next.js 16 in October 2027, Laravel 13 in March 2028, Node.js 24 in April 2028, PHP 8.5 in December 2029. Both frameworks need a major upgrade before then.
- The API needs its own rules: [api-conventions.md](../02-architecture/api-conventions.md).
