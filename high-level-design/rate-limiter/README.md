[All lessons](../../README.md) / High-level design (HLD) / 02

# Distributed rate limiter

> **Can three requests pass a two-request limit?**
> Move the third request across a window boundary and compare the decisions.

[Start with Code Hosting API Token Limits →](https://www.buildround.in/paths/backend-system-design/example?lesson=rate-limiter%2Fapi-token&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path)

## Learning path · Rate Limiting

| # | Mini-project | Skill | Est. |
|---|---|---|---|
| 1 | [Code Hosting API Token Limits](https://www.buildround.in/paths/backend-system-design/example?lesson=rate-limiter%2Fapi-token&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path) | Request budgets | 5 min |
| 2 | [Messenger OTP Sending Limits](https://www.buildround.in/paths/backend-system-design/example?lesson=rate-limiter%2Fotp&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path) | Fixed windows | 10 min |
| 3 | [Shared API Gateway](https://www.buildround.in/paths/backend-system-design/example?lesson=rate-limiter%2Fclients&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path) | Per-client counters | 15 min |
| 4 | [Photo App Login Attempt Limits](https://www.buildround.in/paths/backend-system-design/example?lesson=rate-limiter%2Flogin&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path) | Sliding windows | 20 min |
| 5 | [Maps API Plan Limits](https://www.buildround.in/paths/backend-system-design/example?lesson=rate-limiter%2Fmaps&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path) | Token buckets | 20 min |
| 6 | [Last Slot Checkout](https://www.buildround.in/paths/backend-system-design/example?lesson=rate-limiter%2Frace&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path) | Concurrent decisions | 30 min |

[![Rate Limiter concept diagram on BuildRound](../../images/diagrams/rate-limiter.svg)](../../modules/rate-limiter/)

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

## Interview follow-up questions

- How would you bound memory for a million distinct keys?
- Which endpoints should reject traffic when the quota store is unavailable?

[Learn](https://www.buildround.in/projects?path=learn&module=rate-limiter&utm_source=github&utm_medium=referral&utm_campaign=module_path) · [Practice](https://www.buildround.in/projects?path=practice&module=rate-limiter&utm_source=github&utm_medium=referral&utm_campaign=module_path) · [Interview](https://www.buildround.in/projects?path=interview&module=rate-limiter&utm_source=github&utm_medium=referral&utm_campaign=module_path)

---

[All lessons](../../README.md) · [Next · Ticket booking →](../../high-level-design/ticket-booking/)
