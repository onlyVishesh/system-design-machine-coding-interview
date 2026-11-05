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
