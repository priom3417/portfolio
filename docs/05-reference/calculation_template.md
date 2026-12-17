---
doc: <name>
status: draft
updated: YYYY-MM-DD
---

<!-- Copy to docs/05-reference/<name>.md and add a row in README.md. For a score, a price or another calculation made by rules. -->

# <Name>

> **Purpose:** The factors and weights used to calculate <the result>.

## Scale and method

<Lowest and highest value, rounding, and what the result means. Link the overview section.>

## Factors and weights

| Factor | Weight | Input data | How it is measured | Notes |
|---|---|---|---|---|
| | <total 100%> | | | |

## Calculation

<The formula in words.>

- **Information is missing:** <is the factor left out, or counted as zero?>
- **No result possible:** <when, and what the user sees>

## Examples

| Input | Expected result |
|---|---|
| | |

## Thresholds

This file does not store threshold values. They are settings: [settings-registry.md](../02-architecture/settings-registry.md).

## TODO

- [ ] Decide the factors, their weights and how each is measured.
- [ ] Check the results with real examples. The product owner says which results are right.
- [ ] Product owner verifies → set `status: verified`.
