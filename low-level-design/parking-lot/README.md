[All lessons](../../README.md) / Low-level design (LLD) / 05

# Parking lot

> **Can two gates assign one space?**
> Treat each seat as a parking space and try two competing holds. Design vehicle size and pricing rules separately.

[Start with Cinema Seating Chart →](https://www.buildround.in/paths/backend-system-design/example?lesson=seat-reservations%2Fvenue&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path)

## Related module · Seat Reservations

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

Assign a vehicle to the nearest compatible space and issue a ticket that can be closed only once.

## Functional requirements

- Support compact and large vehicles.
- Prefer a compact space for a small car before falling back to a large space.
- Calculate the fee on exit and return the same receipt on retry.

## Non-functional requirements

- Keep allocation logarithmic in the number of spaces.
- Prevent simultaneous entrances assigning the same space.

## Architecture diagram

```mermaid
flowchart LR
    Gate --> Lot --> Index[Free spaces by size]
    Lot --> Tickets[(Open tickets)]
    Lot --> FeePolicy
```

## Interview follow-up questions

- How would you reserve accessible spaces?
- How would you recover the free index from stored tickets?

[Learn](https://www.buildround.in/projects?path=learn&module=seat-reservations&utm_source=github&utm_medium=referral&utm_campaign=module_path) · [Practice](https://www.buildround.in/projects?path=practice&module=seat-reservations&utm_source=github&utm_medium=referral&utm_campaign=module_path) · [Interview](https://www.buildround.in/projects?path=interview&module=seat-reservations&utm_source=github&utm_medium=referral&utm_campaign=module_path)

---

[All lessons](../../README.md) · [Next · Shopping cart →](../../low-level-design/shopping-cart/)
