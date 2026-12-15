[All lessons](../../README.md) / Machine coding / 11

# Payment reconciler

**[Practice now on BuildRound · Payment Reconciler ↗](https://www.buildround.in/?detail=payment-reconciler)**  ·  [Read the project guide](https://www.buildround.in/guides/payment-reconciler)

Hard · 60 min  ·  Python, Java, Go, C++ or TypeScript

> **Is a duplicate payment always a retry?**
> Replay a payment ID first with the same amount, then with a different amount. Compare the resulting balances.

[![Payment Reconciler concept diagram on BuildRound](../../images/diagrams/payment-reconciler.svg)](https://www.buildround.in/?detail=payment-reconciler)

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

## Practice on BuildRound

**[Open Payment Reconciler ↗](https://www.buildround.in/?detail=payment-reconciler)** · [Examples and requirements](https://www.buildround.in/guides/payment-reconciler)

[![Payment Reconciler assignment and deliverables from BuildRound](../../images/briefs/payment-reconciler.png)](https://www.buildround.in/?detail=payment-reconciler)

Use the project brief for the exact input format and grading rules. The worked example above is an independent interview exercise.

---

[All lessons](../../README.md) · [Next · URL shortener →](../../high-level-design/url-shortener/)
