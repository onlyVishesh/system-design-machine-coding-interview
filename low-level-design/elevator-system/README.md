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
