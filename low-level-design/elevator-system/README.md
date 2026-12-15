[All lessons](../../README.md) / Low-level design (LLD) / 07

# Elevator system

**[Related project on BuildRound · Pixel Job Scheduler ↗](https://www.buildround.in/?detail=transform-scheduler)**  ·  [Read the project guide](https://www.buildround.in/guides/transform-scheduler)

Hard · 60 min  ·  Python, Java, Go, C++ or TypeScript

> **When should a car reverse direction?**
> Practice queue ordering and clock advancement with pixel jobs. Then compare FIFO with the direction-aware elevator dispatcher.

[![Pixel Job Scheduler concept diagram on BuildRound](../../images/diagrams/transform-scheduler.svg)](https://www.buildround.in/?detail=transform-scheduler)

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

## Design considerations

Separate assignment from motion. Prefer a car already approaching in the requested direction, then an idle car, then one that must reverse. Break ties by distance and ID.

Drive each car with discrete ticks. Process door close before motion and forbid a move with open doors. Requeue hall calls when a car becomes unavailable.

## Sample inputs and outputs

```text
A at 6 moving down to 2, B idle at 1
call 4 up → B assigned
repeat call 4 up → still one stop
B reaches 4 → open doors
rider selects 8 → close doors before moving
```

## Interview follow-up questions

- When does direction preference hurt wait times?
- How would you measure starvation under continuous arrivals?

## Related BuildRound project

**[Open Pixel Job Scheduler ↗](https://www.buildround.in/?detail=transform-scheduler)** · [Examples and requirements](https://www.buildround.in/guides/transform-scheduler)

[![Pixel Job Scheduler assignment and deliverables from BuildRound](../../images/briefs/transform-scheduler.png)](https://www.buildround.in/?detail=transform-scheduler)

Use the project brief for the exact input format and grading rules. The worked example above is an independent interview exercise.

---

[All lessons](../../README.md) · [Next · Library management →](../../low-level-design/library-management/)
