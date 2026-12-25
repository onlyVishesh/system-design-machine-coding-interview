[All lessons](../../README.md) / Machine coding / 09

# In-memory key-value store

> **Can an old timer delete a new value?**
> Overwrite a key before its first expiry. Read it at the old deadline and again at the new one.

[Start with Profile Settings Store →](https://www.buildround.in/paths/backend-system-design/example?lesson=in-memory-kv-store%2Fsettings&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path)

## Learning path · In-memory KV Store

| # | Mini-project | Skill | Est. |
|---|---|---|---|
| 1 | [Profile Settings Store](https://www.buildround.in/paths/backend-system-design/example?lesson=in-memory-kv-store%2Fsettings&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path) | Keyed reads and writes | 10 min |
| 2 | [Session Cache](https://www.buildround.in/paths/backend-system-design/example?lesson=in-memory-kv-store%2Fexpiry&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path) | Time to live | 15 min |
| 3 | [Configuration Sandbox](https://www.buildround.in/paths/backend-system-design/example?lesson=in-memory-kv-store%2Fbatch&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path) | Commit and rollback | 20 min |
| 4 | [Save a Game Checkpoint](https://www.buildround.in/paths/backend-system-design/example?lesson=in-memory-kv-store%2Fbackup&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path) | Deep copies | 15 min |
| 5 | [Restore a Session Cache](https://www.buildround.in/paths/backend-system-design/example?lesson=in-memory-kv-store%2Frestore&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path) | Absolute deadlines | 20 min |
| 6 | [Shared Settings Server](https://www.buildround.in/paths/backend-system-design/example?lesson=in-memory-kv-store%2Fshared&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path) | Concurrent access | 30 min |

[![In-memory KV Store concept diagram on BuildRound](../../images/diagrams/in-memory-kv-store.svg)](../../modules/in-memory-kv-store/)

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

## Interview follow-up questions

- What breaks if a deleted key reuses version one?
- How would you persist TTL across restarts?

[Learn](https://www.buildround.in/projects?path=learn&module=in-memory-kv-store&utm_source=github&utm_medium=referral&utm_campaign=module_path) · [Practice](https://www.buildround.in/projects?path=practice&module=in-memory-kv-store&utm_source=github&utm_medium=referral&utm_campaign=module_path) · [Interview](https://www.buildround.in/projects?path=interview&module=in-memory-kv-store&utm_source=github&utm_medium=referral&utm_campaign=module_path)

---

[All lessons](../../README.md) · [Next · Pub/sub broker →](../../machine-coding/pub-sub-broker/)
