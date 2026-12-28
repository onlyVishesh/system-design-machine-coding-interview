[Learning path](../../README.md) / Payments and ledgers

# Scheduled Payments

**A scheduled debit fails for lack of funds. You deposit money later. Does that debit run again?**

**Coming to BuildRound** · This outline previews a future module. [Browse the live modules](../../README.md#start-here).

![Scheduled Payments concept diagram](../../images/diagrams/scheduled-ledger.svg)

## Mini-projects

| # | Mini-project | Skill | Est. |
|---|---|---|---|
| 1 | Wallet Balance Register | Account state | 5 min |
| 2 | Wallet Transfer Desk | Balanced transfers | 10 min |
| 3 | Bill Payment Calendar | Deferred debits | 10 min |
| 4 | Same Day Debit Queue | Deterministic execution | 15 min |
| 5 | Insufficient Funds Register | Terminal failures | 15 min |
| 6 | Payment Clock Replay | Monotonic time | 20 min |

## Final challenge

Scheduled debits compete for whatever balance exists when processing occurs. Process each due instruction once in a defined order, and make an insufficient-funds failure terminal rather than silently retrying later.

### Interview follow-up

If failed debits could retry after a deposit, how would you keep the same bill from being paid twice?

While you wait, [try Inventory Control on BuildRound →](https://www.buildround.in/projects?path=learn&module=inventory-ledger&utm_source=github&utm_medium=referral&utm_campaign=module_path)

[Payment Reconciliation](../payment-reconciler/) · [All modules](../../README.md) · [Exchange Routing](../exchange-router/)
