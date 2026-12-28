[Learning path](../../README.md) / Payments and ledgers

# Payment Reconciliation

**A ledger lists A and B. The payment file lists B and C. Which ID is missing from the file?**

**Coming to BuildRound** · This outline previews a future module. [Browse the live modules](../../README.md#start-here).

![Payment Reconciliation concept diagram](../../images/diagrams/payment-reconciler.svg)

## Mini-projects

| # | Mini-project | Skill | Est. |
|---|---|---|---|
| 1 | Merchant Balance Register | Signed amounts | 5 min |
| 2 | Duplicate Posting Detector | Duplicate and conflict | 15 min |
| 3 | Daily Account Statement | Ordered summaries | 10 min |
| 4 | Settlement File Importer | Batch validation | 15 min |
| 5 | Missing Payment Finder | Two-sided matching | 15 min |
| 6 | Settlement Amount Checker | Exact matching | 15 min |
| 7 | Settlement Replay Journal | Batch identity | 20 min |

## Final challenge

Retried postings and imperfect settlement files can make a balance look correct while hiding mismatches. Track idempotent account records and produce an explicit comparison report for each settlement batch.

### Interview follow-up

How would you reconcile a large settlement file in chunks when retries can appear in different chunks?

While you wait, [try Inventory Control on BuildRound →](https://www.buildround.in/projects?path=learn&module=inventory-ledger&utm_source=github&utm_medium=referral&utm_campaign=module_path)

[Settlement Splitting](../settlement-splitter/) · [All modules](../../README.md) · [Scheduled Payments](../scheduled-ledger/)
