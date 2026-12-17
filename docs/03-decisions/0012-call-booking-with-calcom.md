# 0012: Call booking with Cal.com

- **Date:** 2026-12-17
- **Status:** accepted

## Context
Call Booking (v0.2) uses an external booking service inside the site ([overview §5.6](../00-product/overview.md#56-call-booking)). It must support our own questions in the form, limits, reminders, and a way to count bookings.

## Options considered
1. **Cal.com, free plan for one person.** Own questions, reminders and webhooks are included.
2. **Calendly.** Well known. Cost: webhooks are only in the paid plans, according to third-party comparisons; from about $10 per month.

## Decision
Option 1, the hosted service of Cal.com.

## Consequences
- The calendar loads only after the Visitor presses "Show calendar".
- A webhook tells Laravel about new, cancelled and rescheduled bookings. Laravel keeps only the numbers and the subject, never the name, email or note.
- Not confirmed yet: whether the free plan allows the calendar inside our site, and all the rules of §5.6 ([#11](../00-product/open-questions.md)). Checked before v0.2.
