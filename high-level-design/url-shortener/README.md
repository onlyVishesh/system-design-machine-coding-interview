[All lessons](../../README.md) / High-level design (HLD) / 01

# URL shortener

> **What if two links claim the same alias?**
> Try creating the same custom alias for two destinations. Explain which record survives.

[Start with Concert Poster Links →](https://www.buildround.in/paths/backend-system-design/example?lesson=url-shortener%2Fissue&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path)

## Learning path · URL Shortener

| # | Mini-project | Skill | Est. |
|---|---|---|---|
| 1 | [Concert Poster Links](https://www.buildround.in/paths/backend-system-design/example?lesson=url-shortener%2Fissue&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path) | Two-way lookup | 10 min |
| 2 | [Newsletter Link Registry](https://www.buildround.in/paths/backend-system-design/example?lesson=url-shortener%2Freuse&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path) | Exact matches | 10 min |
| 3 | [Campaign Alias Directory](https://www.buildround.in/paths/backend-system-design/example?lesson=url-shortener%2Falias&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path) | Name collisions | 15 min |
| 4 | [Workshop Registration Deadline](https://www.buildround.in/paths/backend-system-design/example?lesson=url-shortener%2Fexpiry&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path) | Link expiry | 10 min |
| 5 | [Campaign Click Report](https://www.buildround.in/paths/backend-system-design/example?lesson=url-shortener%2Fvisits&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path) | Redirect counts | 15 min |

[![URL Shortener concept diagram on BuildRound](../../images/diagrams/url-shortener.svg)](../../modules/url-shortener/)

## Problem statement

A campaign link will appear on a stadium screen. Design a service that creates short links, redirects visitors and lets the owner disable an abusive destination.

## Functional requirements

- Accept HTTP or HTTPS URLs and optional custom aliases.
- Return a temporary redirect for an active alias and a distinct response for expired links.
- Restrict disabling to the owner.

## Non-functional requirements

- Plan for 50,000 redirects/s and 50 creations/s.
- Target p95 redirect latency below 100 ms and revocation within 30 seconds.

## Architecture diagram

```mermaid
flowchart LR
    Creator --> API --> DB[(Alias registry)]
    Visitor --> Edge --> Cache
    Cache -->|miss| DB
    API -->|purge| Edge
```

## Interview follow-up questions

- What happens if a stale cache fill races a purge?
- How would you absorb a million requests for one alias without counting every click synchronously?

[Learn](https://www.buildround.in/projects?path=learn&module=url-shortener&utm_source=github&utm_medium=referral&utm_campaign=module_path) · [Practice](https://www.buildround.in/projects?path=practice&module=url-shortener&utm_source=github&utm_medium=referral&utm_campaign=module_path) · [Interview](https://www.buildround.in/projects?path=interview&module=url-shortener&utm_source=github&utm_medium=referral&utm_campaign=module_path)

---

[All lessons](../../README.md) · [Next · Distributed rate limiter →](../../high-level-design/rate-limiter/)
