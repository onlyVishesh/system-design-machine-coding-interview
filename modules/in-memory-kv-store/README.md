[Learning path](../../README.md) / Service foundations

# In-memory KV Store

**A session expires at 10. You back it up at 8 and restore it at 12. Is it active?**

[Start with Profile Settings Store →](https://www.buildround.in/paths/backend-system-design/example?lesson=in-memory-kv-store%2Fsettings&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path)

[![In-memory KV Store in Learn mode](../../images/in-memory-kv-store.png)](https://www.buildround.in/projects?path=learn&module=in-memory-kv-store&utm_source=github&utm_medium=referral&utm_campaign=module_path)

## Mini-projects

| # | Mini-project | Question | Est. |
|---|---|---|---|
| 1 | [Profile Settings Store](https://www.buildround.in/paths/backend-system-design/example?lesson=in-memory-kv-store%2Fsettings&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path)<br>Keyed reads and writes | What changes when you delete a setting twice? | 10 min |
| 2 | [Session Cache](https://www.buildround.in/paths/backend-system-design/example?lesson=in-memory-kv-store%2Fexpiry&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path)<br>Time to live | Can an old timeout erase a new session? | 15 min |
| 3 | [Configuration Sandbox](https://www.buildround.in/paths/backend-system-design/example?lesson=in-memory-kv-store%2Fbatch&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path)<br>Commit and rollback | What can another reader see before you commit? | 20 min |
| 4 | [Save a Game Checkpoint](https://www.buildround.in/paths/backend-system-design/example?lesson=in-memory-kv-store%2Fbackup&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path)<br>Deep copies | Can today’s inventory change yesterday’s save? | 15 min |
| 5 | [Restore a Session Cache](https://www.buildround.in/paths/backend-system-design/example?lesson=in-memory-kv-store%2Frestore&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path)<br>Absolute deadlines | Does restoring a backup revive expired sessions? | 20 min |
| 6 | [Shared Settings Server](https://www.buildround.in/paths/backend-system-design/example?lesson=in-memory-kv-store%2Fshared&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path)<br>Concurrent access | Can a reader see half an update? | 30 min |

## Final challenge

An application needs temporary JSON values, reversible work, and named recovery points. Build a store whose transactions and snapshots retain exact values and absolute expiration times.

### Interview follow-up

How would you take a snapshot during writes without blocking every reader for the entire copy?

**Open this module on BuildRound** · [Learn](https://www.buildround.in/projects?path=learn&module=in-memory-kv-store&utm_source=github&utm_medium=referral&utm_campaign=module_path) · [Practice](https://www.buildround.in/projects?path=practice&module=in-memory-kv-store&utm_source=github&utm_medium=referral&utm_campaign=module_path) · [Interview](https://www.buildround.in/projects?path=interview&module=in-memory-kv-store&utm_source=github&utm_medium=referral&utm_campaign=module_path)

[URL Shortener](../url-shortener/) · [All modules](../../README.md) · [Rate Limiting](../rate-limiter/)
