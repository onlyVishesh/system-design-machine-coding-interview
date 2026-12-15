[All lessons](../../README.md) / High-level design (HLD) / 04

# Notification system

**[Related project on BuildRound · Pub/Sub Broker ↗](https://www.buildround.in/?detail=pub-sub-broker)**  ·  [Read the project guide](https://www.buildround.in/guides/pub-sub-broker)

Medium · 50 min  ·  Python, Java, Go, C++ or TypeScript

> **How do you keep a slow subscriber from blocking others?**
> Use the broker to practice message delivery and acknowledgements. Provider retries and opt-outs belong to the design exercise.

[![Pub/Sub Broker concept diagram on BuildRound](../../images/diagrams/pub-sub-broker.svg)](https://www.buildround.in/?detail=pub-sub-broker)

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

## Design considerations

Use a stable key made from event, recipient and channel. Persist delivery intents before acknowledging input. Recheck opt-outs before sending. Apply per-provider backoff with jitter and cap retries.

A timeout may mean the provider accepted a message. Send its idempotency key again when supported. Without that support, explain the tradeoff between possible loss and duplicates.

## Sample inputs and outputs

```text
event E7, user U4 opts into both → two intents
push succeeds, email returns 503 → retry email only
duplicate E7 → no new intents
U4 opts out before retry → suppress pending email
```

## Interview follow-up questions

- How would you prioritize password resets over a newsletter?
- How much backlog builds up during the outage at 200 emails/s?

## Related BuildRound project

**[Open Pub/Sub Broker ↗](https://www.buildround.in/?detail=pub-sub-broker)** · [Examples and requirements](https://www.buildround.in/guides/pub-sub-broker)

[![Pub/Sub Broker assignment and deliverables from BuildRound](../../images/briefs/pub-sub-broker.png)](https://www.buildround.in/?detail=pub-sub-broker)

Use the project brief for the exact input format and grading rules. The worked example above is an independent interview exercise.

---

[All lessons](../../README.md) · [Next · Parking lot →](../../low-level-design/parking-lot/)
