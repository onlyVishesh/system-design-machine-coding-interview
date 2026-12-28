[Learning path](../../README.md) / Queues and event delivery

# Stack Trace Reconstruction

**Two profiler samples arrive at the same time. Should the second be accepted?**

**Coming to BuildRound** · This outline previews a future module. [Browse the live modules](../../README.md#start-here).

![Stack Trace Reconstruction concept diagram](../../images/diagrams/stack-event-processor.svg)

## Mini-projects

| # | Mini-project | Skill | Est. |
|---|---|---|---|
| 1 | Profiler Sample Reader | Monotonic time | 10 min |
| 2 | Shared Call Path Finder | Common prefixes | 10 min |
| 3 | Function Call Timeline | Event ordering | 20 min |
| 4 | Recursive Call Tracker | Frame depth | 15 min |
| 5 | Profiler Checkpoints | Independent snapshots | 15 min |
| 6 | Profiler Replay Console | Time restoration | 20 min |

## Final challenge

Two stack samples reveal which frames ended and which began. Convert their shared prefix into a reproducible event sequence, with named checkpoints for explicitly rewinding the local sample history.

### Interview follow-up

How would you distinguish an intentional rewind from an out-of-order sample during replay?

While you wait, [try Rate Limiting on BuildRound →](https://www.buildround.in/projects?path=learn&module=rate-limiter&utm_source=github&utm_medium=referral&utm_campaign=module_path)

[Tool Call Coordination](../tool-execution-coordinator/) · [All modules](../../README.md)
