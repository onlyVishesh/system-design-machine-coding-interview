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
