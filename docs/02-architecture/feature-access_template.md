---
doc: feature-access
status: draft
updated: YYYY-MM-DD
---

<!-- Copy to feature-access.md. Business decisions here (prices, refunds, expiry) belong to the product owner: ask, never assume. -->

# Feature Access

> **Purpose:** The rules for which features each Plan includes, which features cost Credits, and how code checks access.

## Rules

1. Never hard-code plan names. Always check by feature key. ([CLAUDE.md](../../CLAUDE.md), [§6](../00-product/overview.md#6-revenue-model))
2. The Admin controls which features each Plan includes, without code changes.
3. To add a feature key, add it to this file first, then write the code.
4. Check access on the server, for the action itself, not for the page. If one feature starts another, the other feature's key is checked too.
5. <What counts toward a limit, e.g. only a successful task?>

Admin settings are not Plan limits. They live in [settings-registry.md](settings-registry.md).

## Concepts

Definitions are in the [glossary](../00-product/glossary.md#billing). Their role in this file:

| Term | Role here |
|---|---|
| Plan | A set of feature keys and limits, defined by the Admin |
| Default Plan | The Plan code uses when a customer has no active Subscription |
| Feature Access | The mapping from a Plan to feature keys and limits. Code reads it; it never names a Plan |
| Subscription | Decides which Plan a customer has right now |
| Credit | A purchased balance spent on `credit-based` feature keys <!-- delete if there are no credits --> |

## How code checks access

Code asks only these questions:

1. Can this customer use feature key X?
2. How much of X's limit is left?
3. How many Credits does X cost, and does the customer have enough? <!-- delete if there are no credits -->

Code never asks "Is the customer on `<plan>`?".

```text
✅ can_use(customer, "<feature_key>")
✅ remaining_limit(customer, "<feature_key>")
❌ if customer.plan == "<plan>" then …
```

Implementation: <!-- TODO: decide via ADR -->

## Feature key catalog

All keys are *(proposed)*. Confirm them when the related feature is built.

| Access type | Meaning |
|---|---|
| `always free` | Every Plan includes it, with no limit. Code still checks the key |
| `plan-gated` | On or off per Plan |
| `limit per plan` | A number per period, set for each Plan. `0` means off |
| `credit-based` | Costs Credits |

| Key | Feature | Roadmap item | Access type | Notes |
|---|---|---|---|---|
| `<key>` *(proposed)* | | | | |

Not in the catalog: <features every customer always has, e.g. authentication, account deletion, payments>.

## Starting Plans

These are only the values at launch; code never contains them.

| | Default Plan | <Plan 2> | <Plan 3> |
|---|---|---|---|
| Price | | | |
| Period | | | |
| `<key>` | | | |

## Subscription rules

<!-- Every paid product needs an answer to each row. Not decided → open question. -->

| Topic | Rule |
|---|---|
| Renewal: automatic or manual? | |
| When is the renewal reminder sent? | |
| A payment fails: what happens, and after how long? | |
| The Subscription expires: what can the customer still see, download, edit and delete? | |
| Upgrade or downgrade: when does it start, and what about the time left? | |
| The customer already has more than the new Plan allows | |
| When do limits reset, and do unused amounts carry over? | |
| The Admin changes a Plan: does it affect customers who already paid? | |
| Cancellation | |
| Refunds: when, how and by whom? | |
| Trial: length, and what happens after it? | |

## Credit rules

<!-- Delete if there are no credits. -->

| Topic | Rule |
|---|---|
| How are Credits obtained? | |
| Price, and Credits per feature key | |
| Do they expire? | |
| A task fails: are Credits returned? | |

## What the user sees

Exact design and text: in the feature specs.

| Situation | What the user sees |
|---|---|
| Some of the limit is left | |
| The limit has run out | |
| The Plan does not include the feature | |

The user is told before the task starts, never after entering data or waiting.

## Edge cases

| # | Question |
|---|---|
| | |
