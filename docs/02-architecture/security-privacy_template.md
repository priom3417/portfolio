---
doc: security-privacy
status: draft
updated: YYYY-MM-DD
---

<!-- Copy to security-privacy.md. -->

# Security & Privacy

> **Purpose:** What personal data {{PROJECT_NAME}} holds, where it is stored, who can see it, what goes to outside services, and when it is deleted.

## Rules

1. Personal data is processed only for disclosed purposes. <User data is never sold.>
2. Sensitive documents are never publicly accessible. ([architecture: File storage](overview.md#file-storage))
3. Secrets are never committed. Use `.env`. ([coding-standards.md](../04-guides/coding-standards.md))
4. <Data this product never asks for, e.g. health data, ID numbers>

## Law

<Which data protection laws apply, from the users' country and the server's country. This file is not legal advice.>

A lawyer must confirm before launch:

1. <What consent is needed, and how is it given?>
2. <May data be stored in the server's country and sent to the services below?>
3. <Which records must be kept, and for how long?>
4. <How and when must a data breach be reported?>

## Disclosure & consent

- **Privacy policy:** what is collected and why, how long it is kept, which outside services receive it and in which countries, who in the company can see it, and how users get a copy, correct or delete their data.
- **Sign-up:** <checkbox or other consent; which record is kept of it>
- **Age:** <minimum age, and how it is confirmed>
- **Withdrawing consent:** <how>
- **Changes to the terms or privacy policy:** <how users are told>

## Account security

<!-- Exact values go into the authentication spec. -->
- **Email verification:** 
- **Login limit:** 
- **Error messages:** <do they show whether an account exists?>
- **Change password:** 
- **Admin:** <two-factor authentication; how admin accounts are created>
- **Users:** <two-factor authentication: yes, no or later>

## Personal data inventory

<!-- Every feature that stores personal data adds a row with its spec. -->

| Data | Examples | Where it comes from | Stored as (DB / private file / not stored) | Source |
|---|---|---|---|---|
| Account | Name, email, password, login session | Sign-up / login | DB | [§3](../00-product/overview.md#account-rules) |

## Access & data isolation

- A <user / customer account> can see and change only its own data. Checked in [review-checklist](../04-guides/review-checklist.md#data-safety--privacy) and tested in [testing-strategy](../04-guides/testing-strategy.md#product-rule-tests).
- How it is done: <link the ADR>
- What the answer is for another customer's record: <e.g. 404, so nobody learns that it exists>
- What the Admin can see, and cannot change: <…>

## File storage

- Files that go to private storage: see [architecture: File storage](overview.md#file-storage).
- How files are served to the user: <e.g. after an access check, through a link that expires after a short time>

## Logs

Applies to every log, incl. failed background jobs.

- **User data:** only internal IDs. Never other personal data, passwords, tokens or links to private files.
- **Error messages** can contain user data (e.g. a value in a database error). Remove it before the error is logged.
- **Background jobs** receive IDs, not the user's data.
- **AI tasks:** only the use case, user ID, model, tokens, time taken, and whether it succeeded. Never the prompt or the output. <!-- delete if there is no AI -->
- **Kept for:** <N days>, then deleted automatically.

## Temporary data & deletion

- **Account deletion:** <who can do it, what is deleted, what is kept and why>
- **Copy of their data:** <what the user can download>
- **Inactive accounts:** <…>
- **Database backups:** <deleted after N days>
- **Payment records:** <kept for N years>

## Third-party services

| Service | What data may be sent | Rule | Source |
|---|---|---|---|
| | | | |

## Not decided

| # | Question |
|---|---|
| | |
