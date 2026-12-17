# 0011: Error alerts by our own email, uptime by UptimeRobot

- **Date:** 2026-12-17
- **Status:** accepted

## Context
The admin gets an alert when an error occurs, a backup fails or the site is down. The address for error and backup alerts is changed in the Admin Portal; the alert that the site is down comes from an external service ([overview §4](../00-product/overview.md#language-and-notifications)).

## Options considered
**Errors**
1. **Laravel sends an email.** Free, uses the address from the Admin Portal, and no data goes to another company. Cost: fewer details and no grouping of errors.
2. **Sentry.** Free for 1 user and 5,000 errors per month, with much more detail. Cost: the address is changed in Sentry, which conflicts with the overview, and error data leaves our server.

**Site down**
1. **UptimeRobot.** Free, checks every 5 minutes, commercial use allowed.

## Decision
Laravel sends the error alerts and writes the details to its log. Errors of Next.js are reported to Laravel. UptimeRobot checks the website and the backend.

## Consequences
- The same error does not send an email every time. The exact interval is decided in the feature spec.
- Alerts and logs contain no personal data.
- If Laravel itself cannot run, no error email is sent. UptimeRobot then reports the problem, up to 5 minutes later.
