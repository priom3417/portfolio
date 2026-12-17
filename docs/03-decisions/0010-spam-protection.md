# 0010: Protection against bots with ALTCHA

- **Date:** 2026-12-17
- **Status:** accepted

## Context
The contact form needs an automatic check against bots ([overview §5.9](../00-product/overview.md#59-contact)). External content loads only after the Visitor asks for it, and the site must meet WCAG 2.1 AA.

## Options considered
1. **ALTCHA, open-source core.** Free (MIT), with a PHP library. Runs on our own server. Its makers state that it uses no cookies and no external service, and meets WCAG 2.2 AA.
2. **Cloudflare Turnstile.** Free, well known, no cookie by default. Cost: an external script loads by itself on the Contact page, which would need an exception to the product rule.

## Decision
Option 1, together with the sending limit. Only the open-source core is used, not the paid or cloud parts.

## Consequences
- The check runs in the visitor's browser and is verified by Laravel. Each solution works only once.
- The statements about cookies, external requests and accessibility are the makers' own. They are verified while building the contact form.
- If too much spam still comes through, this decision is reviewed.
