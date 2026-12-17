---
doc: security-privacy
status: draft
updated: 2026-12-17
---

# Security & Privacy

> **Purpose:** What personal data Priom Bhowmik Portfolio holds, where it is stored, who can see it, what goes to outside services, and when it is deleted.

## Rules

1. Personal data is processed only for the purposes named on the Privacy page. It is never sold and never used for advertising.
2. Uploaded files have no direct public path. ([architecture: File storage](overview.md#file-storage))
3. Hidden details of a Confidential Project never reach the public. ([overview §5.2](../00-product/overview.md#52-projects-and-case-studies))
4. Secrets are never committed. Use `.env`. ([coding-standards.md](../04-guides/coding-standards.md))
5. The site never asks a Visitor for a phone number, an address, an ID number, a date of birth or a file.

## Law

The owner lives in Bangladesh, the server is in the EU, and visitors come from all over the world, mainly the US and the EU. The product follows the GDPR of the EU as its standard. The Personal Data Protection Act, 2026 of Bangladesh may also apply.

This file is not legal advice. The owner checks the points below before the launch of the MVP; asking a lawyer is optional. The open points are in [#14](../00-product/open-questions.md):

1. Does the Act of Bangladesh apply to messages from visitors in other countries?
2. Is the privacy note below the contact form enough, or is consent needed, e.g. a tick box? The overview says that there is no tick box ([§5.9](../00-product/overview.md#59-contact)).
3. Which records of the data processing must be kept, and for how long?
4. May the data be sent to the services and countries below, and what is needed for it?
5. How and when must a data breach be reported, and to whom?
6. Does the GDPR require a representative in the EU?

## Disclosure & consent

- **Privacy page:** says what is collected and why, how long it is kept (incl. [backups](#temporary-data--deletion) and the emails kept at Resend), which outside services receive it and in which countries, and how a visitor gets a copy, a correction or the deletion of their data. The Admin checks the text before launch ([overview §5.10](../00-product/overview.md#510-admin-portal)).
- **Contact form:** the privacy note of [overview §5.9](../00-product/overview.md#59-contact), without a tick box.
- **Call booking (v0.2):** the calendar loads only after the Visitor presses "Show calendar" ([overview §5.6](../00-product/overview.md#56-call-booking)).
- **Testimonials (v0.2):** the Admin confirms the permission of the person ([overview §5.5](../00-product/overview.md#55-testimonials)).
- **Newsletter (Later):** only after the Subscriber presses the confirmation link. Withdrawn with the unsubscribe link ([overview §5.8](../00-product/overview.md#58-newsletter)).
- **Age:** no limit ([overview §3](../00-product/overview.md#account-rules)).

## Account security

There is one account: the Admin. The full rules are in [overview §5.10](../00-product/overview.md#510-admin-portal): two-factor authentication, recovery codes, blocking after failed logins, automatic logout, password reset, and changes to the login.

- **Creating the account:** once, during setup, on the server. There is no sign-up page.
- **Error messages:** login and password reset never show whether an email address is correct.
- **Password, two-factor secret and recovery codes:** never stored as plain text.
- **Umami** has its own login. How it is protected is part of the plan that adds it ([ADR 0009](../03-decisions/0009-umami-analytics.md)).

## Personal data inventory

Every feature that stores personal data adds or corrects its row with its spec.

| Data | Examples | Where it comes from | Stored as | Source |
|---|---|---|---|---|
| Contact Message | Name, email, subject, message, budget range, package name | Visitor, contact form | DB | [§5.9](../00-product/overview.md#59-contact) |
| IP address of a Visitor | — | Visitor's request | Redis only, see [Logs and IP addresses](#logs-and-ip-addresses) | [§5.9](../00-product/overview.md#59-contact) |
| Admin account | Login email, password, two-factor secret, recovery codes, session, time and device of the last 10 logins | Setup, login | DB and Redis | [§5.10](../00-product/overview.md#510-admin-portal) |
| Profile | Name, photo, email, LinkedIn, GitHub, city and country, work history, CV | Admin | DB, private file. Published on the site | [§5.1](../00-product/overview.md#51-profile-and-career) |
| Client Name and Other Client Names | — | Admin | DB. Never public | [§5.2](../00-product/overview.md#52-projects-and-case-studies) |
| Visit numbers | Page, where the visitor came from, type of device | Umami script | Umami's database. Without name, email or IP address | [§5.10](../00-product/overview.md#510-admin-portal) |
| CV Downloads, Product Clicks (v0.2) | Date, time, source page | Visitor | DB. Contains no personal data | [§5.1](../00-product/overview.md#51-profile-and-career), [§5.3](../00-product/overview.md#53-products) |
| Testimonial (v0.2) | Name, role, company, photo, LinkedIn link, text | Admin, with permission | DB, private file. Published when visible | [§5.5](../00-product/overview.md#55-testimonials) |
| Call Booking (v0.2) | Name, email, subject, note | Visitor, booking calendar | Only in Cal.com. Our DB has only numbers by subject | [§5.6](../00-product/overview.md#56-call-booking) |
| Subscriber (Later) | Email address | Visitor, newsletter box | DB | [§5.8](../00-product/overview.md#58-newsletter) |

## Access & data isolation

- Visitors have no accounts and can never open stored personal data. Only the logged-in Admin can.
- The API sends only public data, and only to our own website ([api-conventions.md](api-conventions.md)).
- Something that is not public gets 404, so that nobody learns that it exists.
- The Admin sees all data, but cannot change what a Visitor wrote.
- Checked in [review-checklist](../04-guides/review-checklist.md#data-safety--privacy) and tested in [testing-strategy](../04-guides/testing-strategy.md#product-rule-tests).

## File storage

- Where files are: [architecture: File storage](overview.md#file-storage).
- Laravel checks every request for a file and sends it only when its content is public at that moment. There are no links that expire ([ADR 0006](../03-decisions/0006-file-storage.md)).

## Logs and IP addresses

Applies to every log of the server: Laravel, Next.js, the web server, the database, Umami and failed background jobs.

- **No IP address** is written to any log. The web server must be set up for this, because it writes them by default.
- **IP addresses** are only in Redis, for the sending limit and the login block, for at most 1 hour ([ADR 0004](../03-decisions/0004-redis-cache-and-queue.md)).
- **Personal data:** only internal IDs. Never names, email addresses, message texts, client names, passwords or tokens.
- **Error messages** can contain personal data (e.g. a value in a database error). It is removed before the error is logged or sent by email.
- **Background jobs** receive IDs, not the personal data.
- **Kept for:** 14 days, then deleted automatically.

## Temporary data & deletion

- **Contact Messages:** kept until the Admin deletes them ([overview §5.9](../00-product/overview.md#59-contact)).
- **Database and file backups:** encrypted, deleted after 30 days ([ADR 0007](../03-decisions/0007-backups.md)).
- **Emails at Resend:** deleted by Resend after 30 days.

### Visitor Data Request

A Visitor can ask for a copy, a correction or the deletion of their data. The rule is in [overview §3](../00-product/overview.md#account-rules).

1. The request must come from the email address that it is about. If it does not, the Admin writes to that address and waits for a confirmation.
2. The Admin answers within 30 days of the request.
3. For a deletion, the Admin deletes the data:
   - in the Admin Portal
   - in Cal.com (v0.2)
   - in their own mailbox
   - at Resend: the Admin asks Resend support for an early deletion, because it cannot be done in the dashboard
4. The Admin notes the email address and the date in a small list outside the site. An entry is deleted after 30 days, when no backup contains the data anymore.
5. For a correction, the Admin does not edit the message. The Visitor sends a new one, and the old one is deleted.

### After restoring a backup

A backup can bring back deleted data, or make a project public that became confidential later. So before the site is public again, the Admin:

1. repeats every deletion in the list above
2. checks for every Confidential Project that it is still marked as confidential

## Third-party services

Cloudflare, UptimeRobot and GitHub never receive readable visitor data.

| Service | What data may be sent | Rule | Source |
|---|---|---|---|
| Hetzner | All data of the site, because the server is there | Server in the EU (Germany or Finland) | [ADR 0005](../03-decisions/0005-hosting-and-deployment.md) |
| Resend | Emails to the Admin, incl. the full Contact Message; emails to Visitors; later newsletters and the addresses of Subscribers | Stores data in the US for 30 days ([Resend: GDPR](https://resend.com/security/gdpr), read on 2026-12-17). No tracking of opens and clicks | [ADR 0008](../03-decisions/0008-email-with-resend.md) |
| Cloudflare R2 | Backups | Encrypted before they are sent | [ADR 0007](../03-decisions/0007-backups.md) |
| UptimeRobot | Only the addresses of the site and the Admin's email address | — | [ADR 0011](../03-decisions/0011-error-and-uptime-alerts.md) |
| GitHub | Code and docs | No visitor data and no real client name of a Confidential Project | [ADR 0013](../03-decisions/0013-repository-development-and-testing.md) |
| Cal.com (v0.2) | Name, email, subject and note, entered by the Visitor; the package name | Loads only after "Show calendar" | [ADR 0012](../03-decisions/0012-call-booking-with-calcom.md) |

## Not decided

| # | Question |
|---|---|
| [#10](../00-product/open-questions.md) | Hetzner plan, price and exact location |
| [#14](../00-product/open-questions.md) | The points of the law above |
