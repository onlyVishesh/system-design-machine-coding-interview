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

## Sample inputs and outputs

```text
t=0 SET a red TTL 5 → OK
t=3 SET a blue TTL 10 → OK
t=5 GET a → blue
t=13 GET a → missing
```

## Interview follow-up questions

- What breaks if a deleted key reuses version one?
- How would you persist TTL across restarts?

[Return to the problem index](../../README.md)

## Practice

[Practice this topic on BuildRound](https://www.buildround.in/guides/in-memory-kv-store). Use the project brief for the exact implementation contract.
