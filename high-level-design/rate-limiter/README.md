[All lessons](../../README.md) / High-level design (HLD) / 02

# Distributed rate limiter

**[Practice now on BuildRound · Rate Limiter ↗](https://www.buildround.in/?detail=rate-limiter)**  ·  [Read the project guide](https://www.buildround.in/guides/rate-limiter)

Easy · 60 min  ·  Python, Java, Go, C++ or TypeScript

> **Can three requests pass a two-request limit?**
> Move the third request across a window boundary and compare the decisions.

[![Rate Limiter concept diagram on BuildRound](../../images/diagrams/rate-limiter.svg)](https://www.buildround.in/?detail=rate-limiter)

## Problem statement

Protect a checkout API with per-customer quotas. Start with a single process, then explain what changes when any gateway can receive the next request.

## Functional requirements

- Support fixed windows, exact sliding windows and token buckets.
- Return an allow or deny decision and the earliest retry time when known.
- Scope counters by authenticated customer and route.

## Non-functional requirements

- Keep the decision within a 5 ms regional budget at p95.
- Bound idle state and prevent concurrent workers spending the same token.

## Architecture diagram

```mermaid
flowchart LR
    Client --> Gateway --> Policy
    Policy -->|atomic decision| Store[(Quota state)]
    Gateway -->|allowed| Checkout
    Gateway -->|limited| Retry[HTTP 429]
```

## Design considerations

A fixed counter resets at the boundary. A sliding log drops timestamps at or before now minus the window, then counts admitted requests. A token bucket refills up to capacity before spending one token. Keep fractional credit.

Use a single atomic operation per key with an authoritative clock. Expire a bucket only after it would be full. Regional copies can overspend unless each region gets part of the budget.

## Sample inputs and outputs

```text
limit 2 per 10 seconds, requests at 9.8, 9.9, 10.0
fixed windows → allow, allow, allow
sliding window → allow, allow, deny until 19.8
full bucket, capacity 2, refill 1/s → allow, allow, deny until 10.8
```

## Interview follow-up questions

- How would you bound memory for a million distinct keys?
- Which endpoints should reject traffic when the quota store is unavailable?

## Practice on BuildRound

**[Open Rate Limiter ↗](https://www.buildround.in/?detail=rate-limiter)** · [Examples and requirements](https://www.buildround.in/guides/rate-limiter)

[![Rate Limiter assignment and deliverables from BuildRound](../../images/briefs/rate-limiter.png)](https://www.buildround.in/?detail=rate-limiter)

Use the project brief for the exact input format and grading rules. The worked example above is an independent interview exercise.

---

[All lessons](../../README.md) · [Next · Ticket booking →](../../high-level-design/ticket-booking/)
