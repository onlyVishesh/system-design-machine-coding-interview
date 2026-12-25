[All lessons](../../README.md) / Machine coding / 10

# Pub/sub broker

> **What if an acknowledgement disappears?**
> Follow one message through delivery and rejection. Inspect what each subscriber can fetch next.

[Preview Publish and Subscribe](../../modules/pub-sub-broker/) · Interactive module coming soon

## Learning path · Publish and Subscribe

| # | Mini-project | Skill | Est. |
|---|---|---|---|
| 1 | News Topic Directory | Subscriptions | 10 min |
| 2 | Independent Reader Queues | Ordered delivery | 10 min |
| 3 | Unsubscribe Without Data Loss | Message lifetime | 10 min |
| 4 | Delivery Driver Inbox | In-flight messages | 15 min |
| 5 | Delivery Receipt Tracker | Acknowledgements | 15 min |
| 6 | Failed Delivery Retry | Requeueing | 15 min |
| 7 | Slow Consumer Guard | Backpressure | 20 min |

[![Pub/Sub Broker concept diagram on BuildRound](../../images/diagrams/pub-sub-broker.svg)](../../modules/pub-sub-broker/)

## Problem statement

Build an append-only topic where two subscribers progress independently and can retry deliveries.

## Functional requirements

- Append messages with increasing offsets from zero.
- Poll the oldest unacknowledged message per subscriber.
- Accept duplicate acknowledgements without skipping a message.

## Non-functional requirements

- Preserve order within a topic.
- Bound memory by trimming only the acknowledged prefix for all active subscribers.

## Architecture diagram

```mermaid
flowchart LR
    Publisher --> Log[(Topic log)]
    Log --> A[Subscriber A]
    Log --> B[Subscriber B]
    A --> Cursors
    B --> Cursors
```

## Interview follow-up questions

- What happens to a slow subscriber at a retention limit?
- How could multiple in-flight messages preserve a contiguous acknowledgement boundary?

[Browse live modules on BuildRound](https://www.buildround.in/projects?path=learn)

---

[All lessons](../../README.md) · [Next · Payment reconciler →](../../machine-coding/payment-reconciler/)
