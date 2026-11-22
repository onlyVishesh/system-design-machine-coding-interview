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
