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
