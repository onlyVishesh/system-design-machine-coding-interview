[All lessons](../../README.md) / Machine coding / 10

# Pub/sub broker

**[Practice now on BuildRound · Pub/Sub Broker ↗](https://www.buildround.in/?detail=pub-sub-broker)**  ·  [Read the project guide](https://www.buildround.in/guides/pub-sub-broker)

Hard · 60 min  ·  Python, Java, Go, C++ or TypeScript

> **What if an acknowledgement disappears?**
> Follow one message through delivery and rejection. Inspect what each subscriber can fetch next.

[![Pub/Sub Broker concept diagram on BuildRound](../../images/diagrams/pub-sub-broker.svg)](https://www.buildround.in/?detail=pub-sub-broker)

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

## Design considerations

Use absolute offsets and one next offset per subscription. Allow one outstanding message per subscriber. An acknowledgement of the next expected offset advances it by one. Ignore older offsets and reject future ones.

A lost acknowledgement causes redelivery. Consumers that charge money must deduplicate by stable message ID. Retaining every message forever for one disconnected reader needs a policy.

## Sample inputs and outputs

```text
subscribe A and B, publish X and Y → offsets 0 and 1
poll A twice → X then X
ack A 0 twice → next A is Y
poll B → X
```

## Interview follow-up questions

- What happens to a slow subscriber at a retention limit?
- How could multiple in-flight messages preserve a contiguous acknowledgement boundary?

## Practice on BuildRound

**[Open Pub/Sub Broker ↗](https://www.buildround.in/?detail=pub-sub-broker)** · [Examples and requirements](https://www.buildround.in/guides/pub-sub-broker)

[![Pub/Sub Broker assignment and deliverables from BuildRound](../../images/briefs/pub-sub-broker.png)](https://www.buildround.in/?detail=pub-sub-broker)

Use the project brief for the exact input format and grading rules. The worked example above is an independent interview exercise.

---

[All lessons](../../README.md) · [Next · Payment reconciler →](../../machine-coding/payment-reconciler/)
