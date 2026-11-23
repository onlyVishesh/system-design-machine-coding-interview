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

## Architecture diagram

```mermaid
flowchart LR
    Commands --> Store --> Values[(Key map)]
    Clock --> Store
    Store --> Expiry[Deadline heap]
```

## Design considerations

Store value, deadline and a unique version in each entry. On GET, discard expired entries before returning. Use a fake clock in tests.

A heap entry contains deadline, key and version. A background sweep removes the key only if versions still match. Rebuild the heap periodically if hot keys create too many obsolete records.
