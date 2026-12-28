[Learning path](../../README.md) / Queues and event delivery

# Image Job Scheduling

**A worker idles for five ticks. A new job needs three ticks. How much work remains when it arrives?**

**Coming to BuildRound** · This outline previews a future module. [Browse the live modules](../../README.md#start-here).

![Image Job Scheduling concept diagram](../../images/diagrams/transform-scheduler.svg)

## Mini-projects

| # | Mini-project | Skill | Est. |
|---|---|---|---|
| 1 | Pixel Grid Validator | Job admission | 10 min |
| 2 | Photo Rotation Tool | Matrix transforms | 15 min |
| 3 | Print Shop Queue | First-in, first-out scheduling | 15 min |
| 4 | Idle Worker Clock | Unused work | 10 min |
| 5 | Completed Job Register | Job identity | 15 min |

## Final challenge

A small image-processing queue has room for only a few jobs and one logical worker. Advance caller-supplied work units through FIFO jobs and return transformed grids only when each job completes.

### Interview follow-up

If several workers process images at once, which ordering guarantees would you keep?

While you wait, [try Rate Limiting on BuildRound →](https://www.buildround.in/projects?path=learn&module=rate-limiter&utm_source=github&utm_medium=referral&utm_campaign=module_path)

[Exchange Routing](../exchange-router/) · [All modules](../../README.md) · [Subscription Delivery](../subscription-inbox/)
