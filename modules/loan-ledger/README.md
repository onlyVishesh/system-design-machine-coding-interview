[Learning path](../../README.md) / Payments and ledgers

# Loan Lifecycle

**A borrower owes 60 and sends 61. How much remains due?**

**Coming to BuildRound** · This outline previews a future module. [Browse the live modules](../../README.md#start-here).

![Loan Lifecycle concept diagram](../../images/diagrams/loan-ledger.svg)

## Mini-projects

| # | Mini-project | Skill | Est. |
|---|---|---|---|
| 1 | Loan Application Register | Initial state | 5 min |
| 2 | Loan Funding Desk | Transition guards | 10 min |
| 3 | Principal Tracker | Partial repayments | 10 min |
| 4 | Overpayment Guard | Atomic rejection | 10 min |
| 5 | Loan Closure Check | Terminal states | 15 min |

## Final challenge

A loan record moves from creation to funding to full repayment. Enforce that lifecycle, preserve the remaining principal on invalid actions, and make the final repayment transition explicit.

### Interview follow-up

How would you add an auditable interest schedule without changing the history of principal repayments?

While you wait, [try Inventory Control on BuildRound →](https://www.buildround.in/projects?path=learn&module=inventory-ledger&utm_source=github&utm_medium=referral&utm_campaign=module_path)

[Account Payments](../account-payments/) · [All modules](../../README.md) · [Settlement Splitting](../settlement-splitter/)
