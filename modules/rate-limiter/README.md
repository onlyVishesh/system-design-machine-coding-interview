[Learning path](../../README.md) / Service foundations

# Rate Limiting

**One request is allowed per fixed ten-second block starting at 0. Calls arrive at 9 and 10. How many pass?**

[Start with Code Hosting API Token Limits →](https://www.buildround.in/paths/backend-system-design/example?lesson=rate-limiter%2Fapi-token&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path)

[![Rate Limiting in Learn mode](../../images/rate-limiter.png)](https://www.buildround.in/projects?path=learn&module=rate-limiter&utm_source=github&utm_medium=referral&utm_campaign=module_path)

## Mini-projects

| # | Mini-project | Question | Est. |
|---|---|---|---|
| 1 | [Code Hosting API Token Limits](https://www.buildround.in/paths/backend-system-design/example?lesson=rate-limiter%2Fapi-token&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path)<br>Request budgets | What should the API report after the last slot is spent? | 5 min |
| 2 | [Messenger OTP Sending Limits](https://www.buildround.in/paths/backend-system-design/example?lesson=rate-limiter%2Fotp&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path)<br>Fixed windows | Can you send codes at seconds 9 and 10? | 10 min |
| 3 | [Shared API Gateway](https://www.buildround.in/paths/backend-system-design/example?lesson=rate-limiter%2Fclients&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path)<br>Per-client counters | Can one API key exhaust another key’s budget? | 15 min |
| 4 | [Photo App Login Attempt Limits](https://www.buildround.in/paths/backend-system-design/example?lesson=rate-limiter%2Flogin&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path)<br>Sliding windows | When does the oldest login stop counting? | 20 min |
| 5 | [Maps API Plan Limits](https://www.buildround.in/paths/backend-system-design/example?lesson=rate-limiter%2Fmaps&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path)<br>Token buckets | Does a rejected tile request lose partial credit? | 20 min |
| 6 | [Last Slot Checkout](https://www.buildround.in/paths/backend-system-design/example?lesson=rate-limiter%2Frace&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path)<br>Concurrent decisions | What if two workers both see one slot left? | 30 min |

## Final challenge

A client can exhaust its allowance in a burst while another still has room. Build the decision engine that accepts or rejects each request using the supplied timestamp and a separate budget per key.

### Interview follow-up

How would you enforce one client budget across several servers if the shared counter becomes unavailable?

**Open this module on BuildRound** · [Learn](https://www.buildround.in/projects?path=learn&module=rate-limiter&utm_source=github&utm_medium=referral&utm_campaign=module_path) · [Practice](https://www.buildround.in/projects?path=practice&module=rate-limiter&utm_source=github&utm_medium=referral&utm_campaign=module_path) · [Interview](https://www.buildround.in/projects?path=interview&module=rate-limiter&utm_source=github&utm_medium=referral&utm_campaign=module_path)

[In-memory KV Store](../in-memory-kv-store/) · [All modules](../../README.md) · [Shipping Tariffs](../shipping-tariffs/)
