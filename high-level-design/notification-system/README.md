# Notification system

**Medium · 50 minutes**

Implementation languages — Python, Java, Go, C++ or TypeScript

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

[Return to the problem index](../../README.md)

## Practice

[Related exercise on message delivery on BuildRound](https://www.buildround.in/guides/pub-sub-broker). This is a related project with its own requirements.
