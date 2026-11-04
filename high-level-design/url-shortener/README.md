# URL shortener

**Medium · 45 minutes**

Implementation languages — Python, Java, Go, C++ or TypeScript

## Problem statement

A campaign link will appear on a stadium screen. Design a service that creates short links, redirects visitors and lets the owner disable an abusive destination.

## Functional requirements

- Accept HTTP or HTTPS URLs and optional custom aliases.
- Return a temporary redirect for an active alias and a distinct response for expired links.
- Restrict disabling to the owner.

## Non-functional requirements

- Plan for 50,000 redirects/s and 50 creations/s.
- Target p95 redirect latency below 100 ms and revocation within 30 seconds.
