[Learning path](../../README.md) / Data models and queries

# Shipping Tariffs

**Shipping costs 5 up to 2 kg and 8 up to 5 kg. What does a 2 kg parcel cost?**

**Coming to BuildRound** · This outline previews a future module. [Browse the live modules](../../README.md#start-here).

![Shipping Tariffs concept diagram](../../images/diagrams/shipping-tariffs.svg)

## Mini-projects

| # | Mini-project | Skill | Est. |
|---|---|---|---|
| 1 | Courier Rate Sheet | Ordered weight limits | 10 min |
| 2 | Post Office Quote Desk | Inclusive lookup | 10 min |
| 3 | Courier Rate Updates | Atomic replacement | 15 min |

## Final challenge

A shipping quote selects one flat charge from a weight table. A malformed replacement must leave the prior tariff usable, and a weight exactly on a bracket boundary belongs to that bracket.

### Interview follow-up

How could a courier reproduce an old quote after changing its tariff table?

While you wait, [try In-memory KV Store on BuildRound →](https://www.buildround.in/projects?path=learn&module=in-memory-kv-store&utm_source=github&utm_medium=referral&utm_campaign=module_path)

[Rate Limiting](../rate-limiter/) · [All modules](../../README.md) · [Transaction Views](../transaction-view/)
