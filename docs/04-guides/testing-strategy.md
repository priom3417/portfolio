---
doc: testing-strategy
status: draft
updated: 2026-12-17
---

# Testing Strategy

> **Purpose:** What kind of test each task needs, and which product rules must always be protected by tests.

## Principles

1. Every task is proved by a test. ([plan rule 5](../06-plans/README.md#rules))
2. Every acceptance criterion in a spec is proved by at least one automated test. If an automated test is not possible, the plan has a manual check that says what to check and why (see [Manual checks](#manual-checks)). Link each test to its criterion with `Covers: AC-N` in the plan. See the plan template's [coverage section](../06-plans/_template.md#acceptance-criteria-coverage).
3. A task is not finished until the full test suite passes. ([review-checklist: Tests](review-checklist.md#tests))
4. Automated backend and frontend tests are required. ([coding-standards.md](coding-standards.md))

## Test levels

| Level | What it proves | Example in Priom Bhowmik Portfolio | Tool |
|---|---|---|---|
| Unit | One rule or calculation works in isolation | The Client Name Check finds whole words, in capital and small letters | Pest |
| Feature / API | An endpoint or an Admin Portal screen works end to end inside the backend | The API gives 404 for a draft Project | Pest |
| Integration (queue, scheduler) | Background and scheduled work runs and saves the right result | A failed Auto-reply puts a mark on the Contact Message | Pest |
| Frontend | A component behaves as the spec's UI section says | The budget field is shown only for the Subject "Freelance" | Vitest |
| End-to-end | A full user flow works across frontend and backend | A Visitor sends a Contact Message, and the Admin sees it in the Inbox | Playwright |
| Accessibility | A public page has no problem that a tool can find | The Contact page passes the WCAG 2.1 AA rules of axe | Playwright with axe |

Why these tools: [ADR 0013](../03-decisions/0013-repository-development-and-testing.md).

- **End-to-end tests** cover only the few main flows. They run in Chromium, in a desktop and a mobile size, against the real Laravel application with the test database.
- **Backend tests** use PostgreSQL and Redis, the same as on the server. Never SQLite.

Paths:

| Tests | Path |
|---|---|
| Backend: unit | `backend/tests/Unit` |
| Backend: feature, API and integration | `backend/tests/Feature` |
| Website: components and functions | Next to the file, as `<name>.test.ts` or `<name>.test.tsx` |
| End-to-end and accessibility | `frontend/e2e` |

## What to test per task type

| Task type | Minimum test |
|---|---|
| Migration / model | The model saves and reads correctly and its constraints hold |
| Action / business logic | A test for each rule and edge case in the spec |
| API endpoint | Success, validation error, missing or wrong token (401), and content that is not public (404) |
| Admin Portal screen | The Admin can do the action; someone who is not logged in cannot open the screen; every "not allowed" case in the spec shows an error and saves nothing |
| File (image, CV) | A public file opens; a file that is not public gives 404 |
| Webhook | A valid request works; a wrong signature is refused; the same event twice counts once |
| Background / scheduled job | The job runs and saves the expected result; after the last failed attempt, the right warning or mark is there |
| Admin setting | Changing the setting changes behaviour (the value is not hard-coded) |
| Public page | Frontend test for the behaviour in the spec's UI section, and the accessibility test |
| Docs / config only | `manual` check (see [Manual checks](#manual-checks)) |

## Product rule tests

These tests must never break. The first nine rows are the non-negotiable rules in [CLAUDE.md](../../CLAUDE.md), in the same order.

| Rule | Test idea | Source |
|---|---|---|
| No visitor accounts and no payments | The list of all routes has no sign-up and no payment route, and the only login is the one of the Admin Portal | [overview §7](../00-product/overview.md#7-product-boundaries--what-we-will-not-do) |
| Content changes need no deployment | Content that is saved in the Admin Portal appears on the Public Website without a new build | [overview §5.10](../00-product/overview.md#510-admin-portal) |
| Every public page has a clear call to action | Every public page, also the 404 page and every empty state, has its call to action from the spec, and its link works. During the build of the MVP, a call to action to a page that is not built yet is tested by the feature that builds that page (the [roadmap](../00-product/roadmap.md#roadmap)) | [overview §1](../00-product/overview.md#1-core-concept--never-lose-this) |
| English only | Every page says `lang="en"`, and there is no route or switch for another language | [overview §1](../00-product/overview.md#1-core-concept--never-lose-this) |
| Confidential work stays confidential | A Confidential Project with easily found test values in every hidden field: none of them is in any page, API response or email, and its hidden files give 404. Making a published Project confidential removes them at once. For every kind of public text, the Client Name Check refuses a text with the Client Name or an Other Client Name | [overview §5.2](../00-product/overview.md#52-projects-and-case-studies), [§5.10](../00-product/overview.md#510-admin-portal) |
| One Admin only, always with two-factor authentication | A second Admin cannot be created. No page of the Admin Portal opens with only the password, also after a password reset. Two-factor authentication cannot be turned off there | [overview §5.10](../00-product/overview.md#510-admin-portal) |
| No tracking that needs a cookie banner | A Visitor opens every public page: no cookie or other identifier for tracking is stored, and the browser sends no request to a domain that is not ours. From v0.2, the calendar is requested only after "Show calendar" | [overview §1](../00-product/overview.md#1-core-concept--never-lose-this), [§5.6](../00-product/overview.md#56-call-booking) |
| Capabilities that are not released are completely hidden | No public page has a link, button or section for a capability that is not released, and its address shows the 404 page | [overview §9](../00-product/overview.md#9-release-scope) |
| Values come from settings | Changing each setting changes behaviour | [settings-registry.md](../02-architecture/settings-registry.md) |
| Access to stored data | Someone who is not logged in cannot open a Contact Message or any other page of the Admin Portal. The API gives no answer without a valid token | [security-privacy.md](../02-architecture/security-privacy.md#access--data-isolation) |
| Only public content is public | Drafts and hidden entries give 404 in the API, on the website and as files, the same as something that does not exist | [security-privacy.md](../02-architecture/security-privacy.md#access--data-isolation) |
| No personal data in logs | After a Contact Message and after an error, the log and the alert contain no name, email address, message text or IP address | [security-privacy.md](../02-architecture/security-privacy.md#logs-and-ip-addresses) |

## External services in tests

Tests never call real external services. Use fakes or mocks for:

| Service | Rule |
|---|---|
| Resend | Never a real email. Webhooks are sent by the test, with a test signature |
| Umami | A fake answer, also one where it does not answer |
| Cloudflare R2 | A fake disk. Never a real upload |
| Cal.com (v0.2) | Webhooks are sent by the test. The calendar is replaced by a fake page |

Method: Laravel's fakes for mail, HTTP, queue and storage. A request to an address without a fake makes the test fail. In the website, the API client is mocked in Vitest, and outside requests are blocked in Playwright. ALTCHA runs on our own server, so it needs no fake service.

## Test data

- Factories create test models.
- Seeders are of two kinds:
  - **Start values**, also for production: the defaults of the [settings](../02-architecture/settings-registry.md) and the five Skill Categories of [overview §5.1](../00-product/overview.md#51-profile-and-career).
  - **Demo content**, only for local development and tests: completely invented. It refuses to run in production.
- The real content is entered in the Admin Portal and is never in git.
- Never use a real person's data or a real client name.

## Manual checks

- Use a manual check only when an automated test is not possible.
- Write it in the task's "Proved by test" line: `manual — <what to check> (why no automated test)`. ([plan rule 5](../06-plans/README.md#rules))
- The same format applies to an acceptance criterion that cannot have an automated test.
- Record the result in the plan's [Review notes](../06-plans/_template.md#review-notes), with the task number.

Always manual, before the launch of each release, against the [quality targets](../00-product/overview.md#quality-targets):

| Check | Why not automated |
|---|---|
| Lighthouse scores and LCP of the public pages, on the real server | The result depends on the server and the network |
| Accessibility with only the keyboard, with a screen reader and at 200% zoom | axe cannot find every problem |

## Running tests & CI

- Run all tests: <!-- TODO: project-setup --> One command, for the backend, the website and the end-to-end tests, on a test database that is separate from the development data.
- CI: GitHub Actions, from `project-setup`. It runs all tests and checks on Linux for every pull request ([ADR 0013](../03-decisions/0013-repository-development-and-testing.md)).
- The same command is in the "Commands" section of [CLAUDE.md](../../CLAUDE.md#commands).
