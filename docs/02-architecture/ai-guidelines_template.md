---
doc: ai-guidelines
status: draft
updated: YYYY-MM-DD
---

<!-- Copy to ai-guidelines.md. Only for products that use AI. -->

# AI Guidelines

> **Purpose:** Where {{PROJECT_NAME}} uses AI, what goes in and comes out of each AI task, and what AI must never do.

## Core rules

<!-- The first three fit most products. Confirm them, then add the product's own rules with a link to the overview. -->

| Rule | Source |
|---|---|
| AI never invents facts. If data is missing, the field is left empty or says "not mentioned" | |
| Confirmed information is clearly separated from missing or estimated information | |
| Nothing is sent or submitted in the user's name without their review and confirmation | |

## AI use cases

| Use case | Input | Output | Default language | Specific rules | Feature key | Source |
|---|---|---|---|---|---|---|
| | <exactly which data> | | | | `<key>` | |

Not AI (done by rules): <what must be predictable, cheap or explainable>

## Writing quality

<For text that users send or publish: tone, what to avoid.>

- Banned phrases: <!-- TODO: product owner to provide -->
- Good and bad examples: <!-- TODO: product owner to provide -->

## Language rules

| Output | Default | Can switch? | Source |
|---|---|---|---|
| | | | |

## Keeping AI honest

- Where the facts in each output come from: <…>
- The user sees every AI output before it is used: <yes / exceptions>
- Automatic check for invented content: <yes / no, link the ADR>

## AI service layer rules

- All AI calls go through the AI service layer. No provider SDK directly in business logic. ([architecture](overview.md#ai-integration), [coding-standards.md](../04-guides/coding-standards.md))
- The provider is replaceable. The provider and model of each use case come from config.
- Which provider and model, and where prompts are stored: <link the ADR>
- Spending limit: <…>
- Cost and Credits: [feature-access.md](feature-access.md).
- What data may go to the provider: [security-privacy.md](security-privacy.md#third-party-services).
- What may be logged: [security-privacy: Logs](security-privacy.md#logs).

## Prompt structure

Every prompt has these parts:

| Part | Contents |
|---|---|
| Role | What the AI is doing for this use case |
| Inputs | The exact data passed in (from the use case table) |
| Rules | The [Core rules](#core-rules) of this file, plus the use case's specific rules |
| Output format | The structure the code expects back |
| What to do when data is missing | Leave it empty or say "not mentioned". Never guess |

## Testing AI

- See [testing-strategy.md](../04-guides/testing-strategy.md).
- Tests never call a real provider. Use a fake of the AI service layer.
- The product owner reads real output for <N> made-up samples before launch, and after every change to a prompt or model.

## Not decided

| # | Question |
|---|---|
| | |
