---
doc: settings-registry
status: draft
updated: 2026-12-17
---

# Settings Registry

> **Purpose:** The only list of values that the Admin can change: each value's key, default and rules.

## Rules

1. Never hard-code these values. ([CLAUDE.md](../../CLAUDE.md))
2. Defaults live only in this file. Other docs name the setting and link here; they never repeat its default.
3. To add a setting, add it to this file first, then write the code.
4. Code reads settings only through one settings service. ([ADR 0014](../03-decisions/0014-settings-storage.md))
5. Content is not a setting. Entries such as projects, skills, skill categories and the text of the Privacy page have their own tables ([data-model.md](data-model.md)).

Keys marked *(proposed)* are not final yet. Confirm them when the related feature is built.

## Admin settings

| Key | Meaning | Default | Allowed values / validation | Source | Used by |
|---|---|---|---|---|---|
| `notification_email` *(proposed)* | The address that receives the admin notifications. The exceptions are in the overview | The login email address, copied once during setup | Valid email address, required | [§4](../00-product/overview.md#language-and-notifications) | Contact, error alerts, backups |
| `available_for_work` *(proposed)* | Shows the "Available for work" badge | Off | On / off | [§5.1](../00-product/overview.md#51-profile-and-career) | Profile and Career |
| `budget_ranges` *(proposed)* | The budget ranges in the contact form, in order | Not decided ([#5](../00-product/open-questions.md)) | List of texts in USD. May be empty | [§5.9](../00-product/overview.md#59-contact) | Contact |
| `auto_reply_text` *(proposed)* | The text of the Auto-reply | "Thank you for your message. I usually reply within 2 working days." | Required. Must pass the Client Name Check | [§5.9](../00-product/overview.md#59-contact) | Contact |

There are no user settings, because visitors have no accounts.

## Settings in external services

The Admin changes these values in the service itself. They are not in our code or database.

| Value | Where | Source |
|---|---|---|
| Address for the alert that the site is down | UptimeRobot | [§4](../00-product/overview.md#language-and-notifications) |
| Days, hours, limits and email address of call bookings (v0.2) | Cal.com | [§5.6](../00-product/overview.md#56-call-booking) |

## Fixed values (not settings)

The Admin cannot change these values. All other fixed limits are in the rules tables of [overview §5](../00-product/overview.md#5-core-capabilities), marked "No" or "fixed".

| Value | Fixed at | Source |
|---|---|---|
| Currency | USD | [overview](../00-product/overview.md) (header table) |
| Language | English | [§1](../00-product/overview.md#1-core-concept--never-lose-this) |
| Time zone of the Admin | UTC+6 | [§5.2](../00-product/overview.md#52-projects-and-case-studies) |

## Not decided yet

| Value | Question |
|---|---|
| Budget ranges at the start | [#5](../00-product/open-questions.md) |

## Interactions between settings

A changed setting works at once for everything new.

| Settings | Rule |
|---|---|
| `notification_email` and the login email address | Independent after setup: changing one does not change the other |
| `budget_ranges` and existing messages | A message keeps the range as it was when the message was sent, even if the range is later changed or deleted |
| `budget_ranges` is empty | The budget field is hidden in the contact form |
| `auto_reply_text` and Confidential Projects | A project cannot be made confidential while this text contains its client name ([§5.10](../00-product/overview.md#510-admin-portal)) |
