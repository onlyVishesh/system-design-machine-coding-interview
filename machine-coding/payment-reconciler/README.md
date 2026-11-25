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
