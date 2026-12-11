# Library management

**Medium · 45 minutes**

Implementation languages — Python, Java, Go, C++ or TypeScript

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

[Return to the problem index](../../README.md)

## Practice

[Related exercise on inventory accounting on BuildRound](https://www.buildround.in/guides/inventory-ledger). This is a related project with its own requirements.
