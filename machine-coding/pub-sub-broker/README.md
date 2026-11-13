# Pub/sub broker

**Hard · 60 minutes**

Implementation languages — Python, Java, Go, C++ or TypeScript

## Problem statement

Build an append-only topic where two subscribers progress independently and can retry deliveries.

## Functional requirements

- Append messages with increasing offsets from zero.
- Poll the oldest unacknowledged message per subscriber.
- Accept duplicate acknowledgements without skipping a message.

## Non-functional requirements

- Preserve order within a topic.
- Bound memory by trimming only the acknowledged prefix for all active subscribers.
