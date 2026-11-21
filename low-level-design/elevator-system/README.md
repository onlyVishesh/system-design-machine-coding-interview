# Elevator system

**Hard · 60 minutes**

Implementation languages — Python, Java, Go, C++ or TypeScript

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
