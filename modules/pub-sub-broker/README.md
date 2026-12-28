[Learning path](../../README.md) / Queues and event delivery

# Publish and Subscribe

**One of three subscribers has a full queue. How many receive the next publication?**

**Coming to BuildRound** · This outline previews a future module. [Browse the live modules](../../README.md#start-here).

![Publish and Subscribe concept diagram](../../images/diagrams/pub-sub-broker.svg)

## Mini-projects

| # | Mini-project | Skill | Est. |
|---|---|---|---|
| 1 | News Topic Directory | Subscriptions | 10 min |
| 2 | Independent Reader Queues | Ordered delivery | 10 min |
| 3 | Unsubscribe Without Data Loss | Message lifetime | 10 min |
| 4 | Delivery Driver Inbox | In-flight messages | 15 min |
| 5 | Delivery Receipt Tracker | Acknowledgements | 15 min |
| 6 | Failed Delivery Retry | Requeueing | 15 min |
| 7 | Slow Consumer Guard | Backpressure | 20 min |

## Final challenge

One slow subscriber must not receive a partial publication while others advance. Model topic fanout, ordered queues, acknowledgements and explicit backpressure as one coherent broker state.

### Interview follow-up

How would you isolate a slow consumer if publishers must keep serving the other subscribers?

While you wait, [try Rate Limiting on BuildRound →](https://www.buildround.in/projects?path=learn&module=rate-limiter&utm_source=github&utm_medium=referral&utm_campaign=module_path)

[Subscription Delivery](../subscription-inbox/) · [All modules](../../README.md) · [Tool Call Coordination](../tool-execution-coordinator/)
