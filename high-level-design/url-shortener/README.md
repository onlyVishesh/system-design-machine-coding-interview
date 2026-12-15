[All lessons](../../README.md) / High-level design (HLD) / 01

# URL shortener

**[Practice now on BuildRound · URL Shortener ↗](https://www.buildround.in/?detail=url-shortener)**  ·  [Read the project guide](https://www.buildround.in/guides/url-shortener)

Medium · 45 min  ·  Python, Java, Go, C++ or TypeScript

> **What if two links claim the same alias?**
> Try creating the same custom alias for two destinations. Explain which record survives.

[![URL Shortener concept diagram on BuildRound](../../images/diagrams/url-shortener.svg)](https://www.buildround.in/?detail=url-shortener)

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

## Design considerations

Seven base62 characters give about 3.52 trillion possibilities. Random identifiers still collide. Insert under a unique constraint and retry generated aliases only. A requested alias collision should be visible to the caller.

Use a 302 and bound the lifetime of every cached redirect by the earlier of expiry and the revocation budget. Purge on disable. A permanent browser redirect can outlive the service’s control.

## Sample inputs and outputs

```text
create /go for https://example.org → 201 /go
another owner requests /go → 409
GET /go → 302 https://example.org
disable /go, wait 31 seconds, GET /go → 410
```

## Interview follow-up questions

- What happens if a stale cache fill races a purge?
- How would you absorb a million requests for one alias without counting every click synchronously?

## Practice on BuildRound

**[Open URL Shortener ↗](https://www.buildround.in/?detail=url-shortener)** · [Examples and requirements](https://www.buildround.in/guides/url-shortener)

[![URL Shortener assignment and deliverables from BuildRound](../../images/briefs/url-shortener.png)](https://www.buildround.in/?detail=url-shortener)

Use the project brief for the exact input format and grading rules. The worked example above is an independent interview exercise.

---

[All lessons](../../README.md) · [Next · Distributed rate limiter →](../../high-level-design/rate-limiter/)
