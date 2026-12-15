[All lessons](../../README.md) / Low-level design (LLD) / 05

# Parking lot

**[Related project on BuildRound · Seat Reservations ↗](https://www.buildround.in/?detail=seat-reservations)**  ·  [Read the project guide](https://www.buildround.in/guides/seat-reservations)

Medium · 45 min  ·  Python, Java, Go, C++ or TypeScript

> **Can two gates assign one space?**
> Treat each seat as a parking space and try two competing holds. Design vehicle size and pricing rules separately.

[![Seat Reservations concept diagram on BuildRound](../../images/diagrams/seat-reservations.svg)](https://www.buildround.in/?detail=seat-reservations)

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

## Design considerations

Maintain a sorted set per size keyed by walking distance and space ID. Choose the first compatible size, then the nearest space in that set. Update the free index and ticket together.

Charge two credits per started hour with a one-hour minimum. Freeze the receipt when the ticket closes. A second exit must not release a space now held by someone else.

## Sample inputs and outputs

```text
enter small car at 09:00 → compact C1, ticket T1
exit T1 at 10:01 → 4 credits
enter another car → C1, ticket T2
repeat exit T1 → same receipt, T2 still active
```

## Interview follow-up questions

- How would you reserve accessible spaces?
- How would you recover the free index from stored tickets?

## Related BuildRound project

**[Open Seat Reservations ↗](https://www.buildround.in/?detail=seat-reservations)** · [Examples and requirements](https://www.buildround.in/guides/seat-reservations)

[![Seat Reservations assignment and deliverables from BuildRound](../../images/briefs/seat-reservations.png)](https://www.buildround.in/?detail=seat-reservations)

Use the project brief for the exact input format and grading rules. The worked example above is an independent interview exercise.

---

[All lessons](../../README.md) · [Next · Shopping cart →](../../low-level-design/shopping-cart/)
