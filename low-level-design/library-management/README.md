[All lessons](../../README.md) / Low-level design (LLD) / 08

# Library management

> **Can one return release two copies?**
> Use inventory versions to reject a stale update. Model the library’s reader waitlist separately.

[Start with Warehouse Stock Cards →](https://www.buildround.in/paths/backend-system-design/example?lesson=inventory-ledger%2Fstock&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path)

## Related module · Inventory Control

| # | Mini-project | Skill | Est. |
|---|---|---|---|
| 1 | [Warehouse Stock Cards](https://www.buildround.in/paths/backend-system-design/example?lesson=inventory-ledger%2Fstock&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path) | Composite keys | 10 min |
| 2 | [Stock Adjustment Desk](https://www.buildround.in/paths/backend-system-design/example?lesson=inventory-ledger%2Ffloor&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path) | Balance constraints | 10 min |
| 3 | [Stock Count Revisions](https://www.buildround.in/paths/backend-system-design/example?lesson=inventory-ledger%2Fversion&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path) | Version numbers | 10 min |
| 4 | [Last Item Checkout](https://www.buildround.in/paths/backend-system-design/example?lesson=inventory-ledger%2Fconflict&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path) | Stale updates | 20 min |
| 5 | [Warehouse Audit Trail](https://www.buildround.in/paths/backend-system-design/example?lesson=inventory-ledger%2Faudit&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path) | Failed writes | 20 min |

[![Inventory Ledger concept diagram on BuildRound](../../images/diagrams/inventory-ledger.svg)](../../modules/inventory-ledger/)

## Problem statement

A library owns several physical copies of one title. Readers reserve the title while staff scan individual copies.

## Functional requirements

- Check out an available copy and return it by loan ID.
- Queue reservations by title in arrival order.
- Give the next reader a 24-hour collection window.

## Non-functional requirements

- A copy can have at most one active loan.
- Repeated returns must never advance the queue twice.

## Architecture diagram

```mermaid
flowchart LR
    Reader --> Circulation --> Copies[(Copies)]
    Circulation --> Loans[(Loans)]
    Circulation --> Holds[Title waitlist]
```

## Interview follow-up questions

- What if another copy is returned at the same time?
- How should renewals interact with the queue?

[Learn](https://www.buildround.in/projects?path=learn&module=inventory-ledger&utm_source=github&utm_medium=referral&utm_campaign=module_path) · [Practice](https://www.buildround.in/projects?path=practice&module=inventory-ledger&utm_source=github&utm_medium=referral&utm_campaign=module_path) · [Interview](https://www.buildround.in/projects?path=interview&module=inventory-ledger&utm_source=github&utm_medium=referral&utm_campaign=module_path)

---

[All lessons](../../README.md) · [Next · In-memory key-value store →](../../machine-coding/key-value-store/)
