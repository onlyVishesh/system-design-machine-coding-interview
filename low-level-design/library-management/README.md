[All lessons](../../README.md) / Low-level design (LLD) / 08

# Library management

**[Related project on BuildRound · Inventory Ledger ↗](https://www.buildround.in/?detail=inventory-ledger)**  ·  [Read the project guide](https://www.buildround.in/guides/inventory-ledger)

Medium · 45 min  ·  Python, Java, Go, C++ or TypeScript

> **Can one return release two copies?**
> Use inventory versions to reject a stale update. Model the library’s reader waitlist separately.

[![Inventory Ledger concept diagram on BuildRound](../../images/diagrams/inventory-ledger.svg)](https://www.buildround.in/?detail=inventory-ledger)

## Problem statement

A library owns several physical copies of one title. Readers reserve the title while staff scan individual copies.

## Functional requirements

- Check out an available copy and return it by loan ID.
- Queue reservations by title in arrival order.
- Give the next reader a 24-hour collection window.

## Non-functional requirements

- A copy can have at most one active loan.
- Repeated returns must never advance the queue twice.

## Architecture diagram

```mermaid
flowchart LR
    Reader --> Circulation --> Copies[(Copies)]
    Circulation --> Loans[(Loans)]
    Circulation --> Holds[Title waitlist]
```

## Design considerations

Model Title, Copy, Loan and Hold separately. Keep one active loan per copy. On return, atomically close the loan and reserve the copy for the oldest eligible request.

Use a clock to expire an unclaimed reservation. Guard expiry with the current hold ID so a late timer cannot invalidate a replacement.

## Sample inputs and outputs

```text
copy C9 loaned to Ana, Ben and Cai waiting
return L1 at 10:00 → reserve C9 for Ben
return L1 again → Ben still first
next day at 10:00 without pickup → offer C9 to Cai
```

## Interview follow-up questions

- What if another copy is returned at the same time?
- How should renewals interact with the queue?

## Related BuildRound project

**[Open Inventory Ledger ↗](https://www.buildround.in/?detail=inventory-ledger)** · [Examples and requirements](https://www.buildround.in/guides/inventory-ledger)

[![Inventory Ledger assignment and deliverables from BuildRound](../../images/briefs/inventory-ledger.png)](https://www.buildround.in/?detail=inventory-ledger)

Use the project brief for the exact input format and grading rules. The worked example above is an independent interview exercise.

---

[All lessons](../../README.md) · [Next · In-memory key-value store →](../../machine-coding/key-value-store/)
