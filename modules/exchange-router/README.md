[Learning path](../../README.md) / Payments and ledgers

# Exchange Routing

**Two routes pay the same amount. One takes two hops and one takes three. Which wins?**

**Coming to BuildRound** · This outline previews a future module. [Browse the live modules](../../README.md#start-here).

![Exchange Routing concept diagram](../../images/diagrams/exchange-router.svg)

## Mini-projects

| # | Mini-project | Skill | Est. |
|---|---|---|---|
| 1 | Currency Rate Directory | Directed rates | 10 min |
| 2 | Single Exchange Quote | Fraction arithmetic | 10 min |
| 3 | Currency Connection Finder | Hop limits | 15 min |
| 4 | Circular Route Detector | Path-local history | 20 min |
| 5 | Exchange Quote Comparator | Exact fractions | 20 min |
| 6 | Best Route Selector | Tie breaking | 20 min |
| 7 | Travel Money Quote Slip | Output precision | 15 min |

## Final challenge

A directed rate graph can offer several conversion routes. Choose the highest exact rational rate within a hop limit, then resolve ties by path length and lexicographic vertex order.

### Interview follow-up

How would you reduce the cost of searching many routes while respecting the hop limit and cycle rule?

While you wait, [try Inventory Control on BuildRound →](https://www.buildround.in/projects?path=learn&module=inventory-ledger&utm_source=github&utm_medium=referral&utm_campaign=module_path)

[Scheduled Payments](../scheduled-ledger/) · [All modules](../../README.md) · [Image Job Scheduling](../transform-scheduler/)
