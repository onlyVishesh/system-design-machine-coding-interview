[All lessons](../../README.md) / Machine coding / 11

# Payment reconciler

> **Is a duplicate payment always a retry?**
> Replay a payment ID first with the same amount, then with a different amount. Compare the resulting balances.

[Preview Payment Reconciliation](../../modules/payment-reconciler/) · Interactive module coming soon

## Learning path · Payment Reconciliation

| # | Mini-project | Skill | Est. |
|---|---|---|---|
| 1 | Merchant Balance Register | Signed amounts | 5 min |
| 2 | Duplicate Posting Detector | Duplicate and conflict | 15 min |
| 3 | Daily Account Statement | Ordered summaries | 10 min |
| 4 | Settlement File Importer | Batch validation | 15 min |
| 5 | Missing Payment Finder | Two-sided matching | 15 min |
| 6 | Settlement Amount Checker | Exact matching | 15 min |
| 7 | Settlement Replay Journal | Batch identity | 20 min |

[![Payment Reconciler concept diagram on BuildRound](../../images/diagrams/payment-reconciler.svg)](../../modules/payment-reconciler/)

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

## Interview follow-up questions

- How do you handle a settlement file that arrives a day late?
- How would you distinguish a partial refund from a second capture?

[Browse live modules on BuildRound](https://www.buildround.in/projects?path=learn)

---

[All lessons](../../README.md) · [Next · URL shortener →](../../high-level-design/url-shortener/)
