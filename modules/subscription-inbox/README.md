[Learning path](../../README.md) / Queues and event delivery

# Subscription Delivery

**Two readers receive a post. One marks it read. How many still have it unread?**

**Coming to BuildRound** · This outline previews a future module. [Browse the live modules](../../README.md#start-here).

![Subscription Delivery concept diagram](../../images/diagrams/subscription-inbox.svg)

## Mini-projects

| # | Mini-project | Skill | Est. |
|---|---|---|---|
| 1 | Author Follow List | Recipient lookup | 5 min |
| 2 | Newsletter Distribution List | Current followers | 10 min |
| 3 | Publisher Post Register | Scoped IDs | 15 min |
| 4 | Edited Post Detector | JSON comparison | 20 min |
| 5 | Reader News Feed | Read-only snapshots | 15 min |
| 6 | Newsletter Unsubscribe | Retained messages | 10 min |
| 7 | Independent Read Receipts | Subscriber state | 15 min |

## Final challenge

Publisher retries should not duplicate inbox messages. Deliver each new publisher-scoped identity to current followers, preserve publication order, and let each subscriber acknowledge its own copy independently.

### Interview follow-up

How would you resume a partially delivered publication after a restart without redelivering acknowledged posts?

While you wait, [try Rate Limiting on BuildRound →](https://www.buildround.in/projects?path=learn&module=rate-limiter&utm_source=github&utm_medium=referral&utm_campaign=module_path)

[Image Job Scheduling](../transform-scheduler/) · [All modules](../../README.md) · [Publish and Subscribe](../pub-sub-broker/)
