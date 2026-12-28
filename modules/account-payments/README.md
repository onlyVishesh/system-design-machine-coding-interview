[Learning path](../../README.md) / Payments and ledgers

# Account Payments

**The same owner retries a payment with the same ID and amount but a different account. What is it?**

**Coming to BuildRound** · This outline previews a future module. [Browse the live modules](../../README.md#start-here).

![Account Payments concept diagram](../../images/diagrams/account-payments.svg)

## Mini-projects

| # | Mini-project | Skill | Est. |
|---|---|---|---|
| 1 | Account Balance Book | Signed postings | 5 min |
| 2 | Payment Retry Filter | Idempotency | 10 min |
| 3 | Posting Conflict Desk | Immutable payloads | 15 min |
| 4 | Merchant Account Register | Scoped identifiers | 15 min |

## Final challenge

Different owners can reuse payment IDs without sharing balances. Within an owner, a retry must post once and a changed payload must produce a conflict rather than quietly moving money twice.

### Interview follow-up

What should happen if the process crashes between recording a payment identifier and updating the balance?

While you wait, [try Inventory Control on BuildRound →](https://www.buildround.in/projects?path=learn&module=inventory-ledger&utm_source=github&utm_medium=referral&utm_campaign=module_path)

[Payment Drafts](../payment-draft-validator/) · [All modules](../../README.md) · [Loan Lifecycle](../loan-ledger/)
