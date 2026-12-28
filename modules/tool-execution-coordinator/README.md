[Learning path](../../README.md) / Queues and event delivery

# Tool Call Coordination

**A completed tool call is repeated with the same ID and inputs. Is the budget charged again?**

**Coming to BuildRound** · This outline previews a future module. [Browse the live modules](../../README.md#start-here).

![Tool Call Coordination concept diagram](../../images/diagrams/tool-execution-coordinator.svg)

## Mini-projects

| # | Mini-project | Skill | Est. |
|---|---|---|---|
| 1 | Worker Pool Setup | Configuration | 10 min |
| 2 | Tool Budget Desk | Admission control | 15 min |
| 3 | Pending Request Register | Request identity | 15 min |
| 4 | Worker Completion Desk | Resource release | 15 min |
| 5 | Tool Result Cache | Replay handling | 15 min |
| 6 | Worker Activity Monitor | Independent histories | 20 min |

## Final challenge

Offline requests compete for a finite admission budget and pending capacity. Admit each request once, accept supplied completion values, and replay completed identities without charging their cost again.

### Interview follow-up

How would you recover when a remote tool finishes its work but the coordinator never receives the result?

While you wait, [try Rate Limiting on BuildRound →](https://www.buildround.in/projects?path=learn&module=rate-limiter&utm_source=github&utm_medium=referral&utm_campaign=module_path)

[Publish and Subscribe](../pub-sub-broker/) · [All modules](../../README.md) · [Stack Trace Reconstruction](../stack-event-processor/)
