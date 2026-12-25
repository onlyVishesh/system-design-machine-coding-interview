[All lessons](../../README.md) / High-level design (HLD) / 03

# Ticket booking

> **Who gets the last seat?**
> Trace one confirmation exactly at expiry. Check the project’s boundary rule before you implement it.

[Start with Cinema Seating Chart →](https://www.buildround.in/paths/backend-system-design/example?lesson=seat-reservations%2Fvenue&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path)

## Learning path · Seat Reservations

| # | Mini-project | Skill | Est. |
|---|---|---|---|
| 1 | [Cinema Seating Chart](https://www.buildround.in/paths/backend-system-design/example?lesson=seat-reservations%2Fvenue&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path) | Seat numbering | 5 min |
| 2 | [Cinema Seat Holds](https://www.buildround.in/paths/backend-system-design/example?lesson=seat-reservations%2Fhold&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path) | Temporary ownership | 10 min |
| 3 | [Group Ticket Desk](https://www.buildround.in/paths/backend-system-design/example?lesson=seat-reservations%2Fgroup&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path) | Atomic allocation | 15 min |
| 4 | [Booking Countdown](https://www.buildround.in/paths/backend-system-design/example?lesson=seat-reservations%2Ftimeout&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path) | Hold expiry | 15 min |
| 5 | [Ticket Confirmation](https://www.buildround.in/paths/backend-system-design/example?lesson=seat-reservations%2Fconfirm&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path) | Permanent bookings | 15 min |
| 6 | [Box Office Cancellations](https://www.buildround.in/paths/backend-system-design/example?lesson=seat-reservations%2Fcancel&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path) | Hold lifecycle | 15 min |
| 7 | [Booking Clock Replay](https://www.buildround.in/paths/backend-system-design/example?lesson=seat-reservations%2Fclock&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path) | Time validation | 20 min |

[![Seat Reservations concept diagram on BuildRound](../../images/diagrams/seat-reservations.svg)](../../modules/seat-reservations/)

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

## Interview follow-up questions

- How would you claim adjacent seats all or nothing?
- How does your design recover if the process dies after committing the sale?

[Learn](https://www.buildround.in/projects?path=learn&module=seat-reservations&utm_source=github&utm_medium=referral&utm_campaign=module_path) · [Practice](https://www.buildround.in/projects?path=practice&module=seat-reservations&utm_source=github&utm_medium=referral&utm_campaign=module_path) · [Interview](https://www.buildround.in/projects?path=interview&module=seat-reservations&utm_source=github&utm_medium=referral&utm_campaign=module_path)

---

[All lessons](../../README.md) · [Next · Notification system →](../../high-level-design/notification-system/)
