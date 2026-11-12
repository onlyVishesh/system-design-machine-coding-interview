# In-memory key-value store

**Medium · 45 minutes**

Implementation languages — Python, Java, Go, C++ or TypeScript

## Problem statement

Implement a store with expiring values. Overwriting a key must make its previous expiry harmless.

## Functional requirements

- Implement SET, GET and DELETE.
- Accept a positive TTL in seconds or no expiry.
- Treat a key as absent exactly at its deadline.

## Non-functional requirements

- Target expected constant-time reads with lazy expiry.
- Explain how to reclaim expired keys that are never read.
