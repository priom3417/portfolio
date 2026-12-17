---
doc: product-overview
version: 1.0
status: draft
updated: YYYY-MM-DD
owner: <name or role of the product owner>
---

<!-- Copy to overview.md. This is the only document you must write yourself. Rough notes are fine: /start-project puts them in order and asks about what is missing.
     Do not write technology choices here. Keep the section numbers: other documents link to them. Status becomes `approved` when stage S1 is approved. -->

# {{PROJECT_NAME}} — Product Overview

> The single source of truth for **what** {{PROJECT_NAME}} is and **why**. Technical details live in [../02-architecture/](../02-architecture/overview.md); feature details live in [../01-features/](../01-features/README.md).

| | |
|---|---|
| **Product** | {{PROJECT_NAME}} |
| **Type** | <e.g. appointment management SaaS> |
| **Model** | <e.g. B2B subscription, B2C freemium> |
| **Users** | <who it is for> |
| **Country / market** | <where the users are> |
| **Currency** | <e.g. USD> |
| **UI languages** | <all languages, and the default> |
| **Tagline** | <optional> |

---

## 1. Core concept — never lose this

Every feature, design and technical decision must respect these points. If a request conflicts with them, stop and ask the product owner.

<!-- 5–8 points. What it is, what it is NOT, what the user always controls, what must never happen. -->
1. **<Point in a few words>.** <Explanation, with the only allowed exceptions.>
2. **<Point>.** <Explanation>

---

## 2. Problem

<What is hard for the users today?>

- <problem>

### How people solve it today

| Need | Current tool |
|---|---|
| | |

<Why these tools are not enough, and what {{PROJECT_NAME}} does better.>

---

## 3. Target users

### Primary user groups

| Group | Who | Key needs |
|---|---|---|
| | | |

### Secondary audience

<Others who use it, or "None".>

### Account rules

<!-- Delete what does not apply. Undecided points become open questions. -->
- **Who can sign up:** <anyone / by invitation / created by the admin>
- **Account structure:** <one person per account / a company account with members and roles>
- **Roles:** <role → what it may do>
- **Login:** <email and password / social login / …>
- **Email verification:** <needed before use or not>
- **Age or country limits:** <…>
- **Account deletion and a copy of their data:** <who can do it, and what is kept>

---

## 4. Product surfaces

| Surface | Audience | Purpose |
|---|---|---|
| **Landing Page** | Public | <marketing, pricing, links to sign-up and login> |
| **User Portal** | Signed-in users | <…> |
| **Admin Portal** | <product owner only / staff> | <…> |

**Platform:** <responsive web app / mobile app / browser extension / …>

**Language:** <which surfaces and generated documents are in which language>

**Notifications:** <channels, and what is sent>

---

## 5. Core capabilities

<!-- One subsection per capability, 5.1, 5.2 … Copy the block below. Write the rules here in full: other documents only link to them.
     Good rules say the value, who can change it, and what happens in the unusual cases. -->

### 5.1 <Capability>

<What the user can do, and why it matters.>

#### How it works

1. <step>

#### Rules

| Rule | Value | Admin-configurable |
|---|---|---|
| | | |

#### Unusual cases

- <Empty, expired, deleted, not allowed, failed: what does the user see?>

### 5.2 <Capability>

### 5.N Admin Portal

<!-- Give it the next free number. -->
Used by <who>. Required capabilities:

- Manage users: <what the admin can see and do, and what the admin can never do>
- <…>

---

## 6. Revenue model

| Topic | Decision |
|---|---|
| Plans | <free plan? paid plans? trial?> |
| Plan ↔ feature mapping | <dynamic, controlled from the Admin Portal / fixed> |
| Prices and limits | <or: in feature-access.md, set by the admin> |
| Credits / pay per use | <yes or no> |
| Payment gateways | <…> |
| Renewal | <automatic / manual> |
| Refund policy | <…> |

### Revenue principles

- <e.g. what always stays free, what users are always told>

---

## 7. Product boundaries — what we will not do

<!-- As important as the features. Each one prevents unwanted work later. -->
1. **No <thing>** — <why, and the only exception if there is one>.
2. **No unapproved feature expansion** — anything outside this document must be approved by the product owner first.

---

## 8. Success metrics

| Metric | What it tells us |
|---|---|
| | |

---

## 9. Release scope

| Release | Includes |
|---|---|
| **MVP (v0.1)** | <the smallest product that is useful and can be sold> |
| **Next (v0.2)** | |
| **Later** | Not scheduled: |

Detailed breakdown: [roadmap.md](roadmap.md).

---

## 10. Deferred decisions

Intentionally not decided yet. Do not assume answers. This table lists only the main product-level topics. The full list is [open-questions.md](open-questions.md). If the two differ, open-questions.md is correct.

| Topic | Decide when |
|---|---|
| | |

---

## 11. Vision

<Where the product should be in a few years, and its priorities, e.g. simplicity, trust, speed.>
