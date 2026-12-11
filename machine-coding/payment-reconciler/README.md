# Payment reconciler

**Hard · 60 minutes**

Implementation languages — Python, Java, Go, C++ or TypeScript

## Problem statement

Compare an internal ledger with a payment provider export. Explain every difference without silently pairing incompatible payments.

## Functional requirements

- Match by provider account and payment ID.
- Compare amount in minor units and currency.
- Classify missing, unexpected, mismatched and conflicting records.

## Non-functional requirements

- Produce deterministic output regardless of input order.
- Process a million rows without quadratic scans.

## Architecture diagram

```mermaid
flowchart LR
    Ledger --> Normalize
    Export --> Normalize
    Normalize --> Group[Group by composite key]
    Group --> Compare --> Report
```

## Design considerations

Index rows by account and ID. Collapse identical duplicates. If the same source supplies two different amounts for one key, flag a conflict before comparing sides. Never offset a surplus in one currency against a shortage in another.

Sort report keys for reproducibility. Hash grouping takes expected linear time before sorting. For larger files, sort each input externally and merge groups in key order.

## Sample inputs and outputs

```text
ledger USD cents A=500 B=700 C=200
provider USD cents A=500 A=500 B=701 D=200
A → matched once, B → mismatch +1
C → missing from provider, D → unexpected
```

## Interview follow-up questions

- How do you handle a settlement file that arrives a day late?
- How would you distinguish a partial refund from a second capture?

[Return to the problem index](../../README.md)

## Practice

[Practice this topic on BuildRound](https://www.buildround.in/guides/payment-reconciler). Use the project brief for the exact implementation contract.
