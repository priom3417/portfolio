---
doc: open-questions
status: draft
updated: 2026-12-17
---

# Open Questions

> **Purpose:** Every question that is still `open`, so Claude Code never assumes an answer.

## Questions

| # | Question | Source | Blocks | Decide by | Status | Decision / Link |
|---|---|---|---|---|---|---|
| 2 | What is the domain name? Which addresses do the backend, the Admin Portal and Umami get, e.g. `api.`? The backend is a separate application ([ADR 0001](../03-decisions/0001-separate-website-and-backend.md)). | [overview §10](overview.md#10-deferred-decisions) | MVP launch | Before MVP | open | — |
| 3 | Which 3–5 projects become case studies, and which of them are confidential? | [overview §10](overview.md#10-deferred-decisions) | MVP launch (content) | Before MVP | open | — |
| 5 | Which budget ranges does the contact form have at the start, in USD? | [overview §10](overview.md#10-deferred-decisions), [§5.9](overview.md#59-contact) | Contact, `settings-registry.md` | Before MVP | open | — |
| 6 | Who will the testimonials come from? Needed before v0.2. | [overview §10](overview.md#10-deferred-decisions) | Testimonials (content) | Post-MVP | open | — |
| 7 | On which days and hours can calls be booked? Needed before v0.2. | [overview §10](overview.md#10-deferred-decisions), [§5.6](overview.md#56-call-booking) | Call Booking | Post-MVP | open | — |
| 8 | What are the target numbers for the success metrics? Decide after the first 3 months of results. | [overview §10](overview.md#10-deferred-decisions), [§8](overview.md#8-success-metrics) | — | Post-MVP | open | — |
| 9 | Which address gets the test email of a newsletter: the login email address or the address for admin notifications? | [overview §5.8](overview.md#58-newsletter) | Newsletter | During feature spec | open | — |
| 10 | Which Hetzner plan is available at which price, and in which of the two countries? | [ADR 0005](../03-decisions/0005-hosting-and-deployment.md) | MVP launch | Before MVP | open | Decided: in the EU, Germany or Finland |
| 11 | Does the free plan of Cal.com allow the calendar inside our site, and support every rule of overview §5.6? Check before v0.2. | [ADR 0012](../03-decisions/0012-call-booking-with-calcom.md) | Call Booking | Post-MVP | open | — |
| 12 | How are newsletters sent when there are more subscribers than the free plan of Resend allows per day (100 emails)? | [ADR 0008](../03-decisions/0008-email-with-resend.md) | Newsletter | Post-MVP | open | — |
| 13 | Which web server stands in front of the applications and handles HTTPS? | [ADR 0005](../03-decisions/0005-hosting-and-deployment.md) | `production-deployment` | During feature spec | open | — |
| 14 | What do the GDPR and the Personal Data Protection Act, 2026 of Bangladesh require from this site: consent in the contact form (e.g. a tick box), records, sending data to other countries, reporting a data breach, a representative in the EU? | [security-privacy.md](../02-architecture/security-privacy.md#law) | Contact, Privacy page, MVP launch | Before MVP | open | — |
| 15 | Which tool makes the documentation of the API? | [api-conventions.md](../02-architecture/api-conventions.md) | `project-setup` | During feature spec | open | — |
| 16 | How often does the same error send an alert email to the Admin? | [ADR 0011](../03-decisions/0011-error-and-uptime-alerts.md) | `backups-alerts` | During feature spec | open | — |

**Decide by** values:

| Value | Meaning |
|---|---|
| Before MVP | Needed before MVP coding (or launch) can finish |
| During feature spec | Decide while writing the related feature spec in [01-features](../01-features/README.md) |
| Post-MVP | Not needed for MVP (v0.1). See [roadmap.md](roadmap.md) |

## How to use

**Add a question**
1. Add a row at the bottom with the **Next number** below, then raise it by one.
   Never reuse or renumber a number.
2. Link the exact source section. Set Status to `open`.

Next number: **17**

**Record a decision**
1. Write the decision where it belongs:
   - Technical choice → an ADR in [03-decisions](../03-decisions/README.md).
   - Product or feature rule → the feature spec, or [overview.md](overview.md).
2. Update the source document so it no longer says "not decided".
3. Delete the row, and remove every link to this question in other docs.
   If only a part is decided, keep the row and write that part under "Decision / Link".
4. Name the question in the commit message (e.g. `Decide #12: ...`), so git keeps the history.

**For Claude Code**
- Never assume an answer to an `open` question. Ask the product owner.
- If you find a new undecided point while working, add it here and ask.
