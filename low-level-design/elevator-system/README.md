[All lessons](../../README.md) / Low-level design (LLD) / 07

# Elevator system

> **When should a car reverse direction?**
> Practice queue ordering and clock advancement with pixel jobs. Then compare FIFO with the direction-aware elevator dispatcher.

[Preview Image Job Scheduling](../../modules/transform-scheduler/) · Interactive module coming soon

## Related module · Image Job Scheduling

| # | Mini-project | Skill | Est. |
|---|---|---|---|
| 1 | Pixel Grid Validator | Job admission | 10 min |
| 2 | Photo Rotation Tool | Matrix transforms | 15 min |
| 3 | Print Shop Queue | First-in, first-out scheduling | 15 min |
| 4 | Idle Worker Clock | Unused work | 10 min |
| 5 | Completed Job Register | Job identity | 15 min |

[![Pixel Job Scheduler concept diagram on BuildRound](../../images/diagrams/transform-scheduler.svg)](../../modules/transform-scheduler/)

## Problem statement

Model two elevators serving ten floors. A rider calls from floor 4 going up while one car is already moving down.

## Functional requirements

- Distinguish hall calls from requests inside a car.
- Assign each hall call to one car and merge duplicate stops.
- Skip cars taken out of service.

## Non-functional requirements

- Use deterministic decisions for repeatable simulations.
- Under finite demand, every reachable pending stop must eventually be served.

## Architecture diagram

```mermaid
flowchart LR
    Hall --> Dispatcher --> CarA
    Dispatcher --> CarB
    CarA --> StopsA[Ordered stops A]
    CarB --> StopsB[Ordered stops B]
```

## Interview follow-up questions

- When does direction preference hurt wait times?
- How would you measure starvation under continuous arrivals?

[Browse live modules on BuildRound](https://www.buildround.in/projects?path=learn)

---

[All lessons](../../README.md) · [Next · Library management →](../../low-level-design/library-management/)
