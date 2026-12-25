[All lessons](../../README.md) / High-level design (HLD) / 04

# Notification system

> **How do you keep a slow subscriber from blocking others?**
> Use the broker to practice message delivery and acknowledgements. Provider retries and opt-outs belong to the design exercise.

[Preview Publish and Subscribe](../../modules/pub-sub-broker/) · Interactive module coming soon

## Related module · Publish and Subscribe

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

A shipment event triggers email and push notifications. The push provider is healthy while email is down for twenty minutes. Keep both channels independently observable.

## Functional requirements

- Fan out an event to opted-in channels.
- Track delivery attempts separately for each channel.
- Retry transient errors and surface permanent failures.

## Non-functional requirements

- Absorb 10,000 events/s in a burst.
- Avoid head-of-line blocking across providers and keep personal data out of logs.

## Architecture diagram

```mermaid
flowchart LR
    Events --> Router --> Preferences
    Router --> EmailQueue --> EmailWorker
    Router --> PushQueue --> PushWorker
    EmailWorker --> Ledger[(Delivery attempts)]
    PushWorker --> Ledger
```

## Interview follow-up questions

- How would you prioritize password resets over a newsletter?
- How much backlog builds up during the outage at 200 emails/s?

[Browse live modules on BuildRound](https://www.buildround.in/projects?path=learn)

---

[All lessons](../../README.md) · [Next · Parking lot →](../../low-level-design/parking-lot/)
