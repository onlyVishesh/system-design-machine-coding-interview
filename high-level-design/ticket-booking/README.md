# Ticket booking

**Hard · 60 minutes**

Implementation languages — Python, Java, Go, C++ or TypeScript

## Problem statement

Two buyers choose seat C7 from a stale map. Give the winner five minutes to pay and handle a delayed confirmation after the seat has changed hands.

## Functional requirements

- Browse availability and hold a seat.
- Confirm only the current hold and support idempotent retries.
- Reconcile a payment received after expiry.

## Non-functional requirements

- Never issue two tickets for one seat and show.
- Keep browsing available if the write path is overloaded.

## Architecture diagram

```mermaid
flowchart LR
    Browse --> Map[Cached seat map]
    Buyer --> Booking --> Seats[(Seat and hold records)]
    Payments --> Booking
    Seats --> Outbox --> Tickets
```

## Design considerations

The primary key is show plus seat. Claim with a conditional write when free or expired. Issue a new hold ID on every acquisition. A release or confirmation must match this ID, even when the buyer is the same.

Use database time and a half-open hold interval. Write the ticket and outbox record in one transaction. A sweeper improves housekeeping but does not decide correctness.

## Sample inputs and outputs

```text
t=0 A holds C7 → H1
t=299 B requests C7 → conflict
t=300 B requests C7 → H2
t=301 payment for H1 → reconcile, keep H2
t=302 confirm H2 twice → one ticket
```

## Interview follow-up questions

- How would you claim adjacent seats all or nothing?
- How does your design recover if the process dies after committing the sale?

[Return to the problem index](../../README.md)

## Practice

[Practice this topic on BuildRound](https://www.buildround.in/guides/seat-reservations). Use the project brief for the exact implementation contract.
