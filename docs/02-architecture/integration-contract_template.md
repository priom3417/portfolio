---
doc: <system>-contract
status: draft
updated: YYYY-MM-DD
---

<!-- Copy to <system>-contract.md, one per separate system of ours that exchanges data with this product.
     Not for outside services like a payment gateway: their own documentation is the contract. -->

# <System> Contract

> **Purpose:** What <System> and {{PROJECT_NAME}} send each other, and which system proves each rule. Change it here first, then in both systems.

How they are connected: <link the ADR>.

## Rules

1. Every record has a stable ID, so sending it again updates it and never duplicates it.
2. Every fact is one of: a **value**, **not mentioned**, or **unclear**. The sender never guesses.
3. Values come from [05-reference](../05-reference/README.md) where a list exists.
4. A record that breaks this contract is rejected, the reason is logged and the sender is told. <The other records in the batch are still accepted.>

## <System> → {{PROJECT_NAME}}

| Field | Required? | Format / values | Used for |
|---|---|---|---|
| Stable ID | Yes | | |

## {{PROJECT_NAME}} → <System>

| Field | Required? | Format / values | Used for |
|---|---|---|---|
| | | | |

Never sent: <e.g. who the user is>

## Changes

<What happens when a record is changed, removed or comes back.>

## Who proves what

| Rule | Proved by |
|---|---|
| | <System> / {{PROJECT_NAME}} |

**Contract examples:** example records, valid and invalid, are kept in this repository. Both systems run their tests with the same examples.
