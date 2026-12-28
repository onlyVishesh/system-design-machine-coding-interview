[Learning path](../../README.md) / Data models and queries

# Transaction Views

**You select debits, then refresh the bank feed. Which rows appear?**

**Coming to BuildRound** · This outline previews a future module. [Browse the live modules](../../README.md#start-here).

![Transaction Views concept diagram](../../images/diagrams/transaction-view.svg)

## Mini-projects

| # | Mini-project | Skill | Est. |
|---|---|---|---|
| 1 | Statement Importer | Record validation | 10 min |
| 2 | Wallet Activity Filters | Signed amounts | 5 min |
| 3 | Bank Feed Refresh | Saved filters and copies | 15 min |

## Final challenge

A transaction refresh should preserve the user’s selected credit or debit view. Store the source rows independently from the filter so changing the view never destroys records.

### Interview follow-up

How would you prevent a slow refresh from replacing newer transactions while a customer changes filters?

While you wait, [try In-memory KV Store on BuildRound →](https://www.buildround.in/projects?path=learn&module=in-memory-kv-store&utm_source=github&utm_medium=referral&utm_campaign=module_path)

[Shipping Tariffs](../shipping-tariffs/) · [All modules](../../README.md) · [Sales Analytics](../sales-analytics/)
