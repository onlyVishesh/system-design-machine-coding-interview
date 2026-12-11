# Distributed rate limiter

**Easy · 60 minutes**

Implementation languages — Python, Java, Go, C++ or TypeScript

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

[Return to the problem index](../../README.md)

## Practice

[Practice this topic on BuildRound](https://www.buildround.in/guides/rate-limiter). Use the project brief for the exact implementation contract.
