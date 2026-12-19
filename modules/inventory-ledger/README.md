[Learning path](../../README.md) / Ownership and shared resources

# Inventory Control

**Two workers read stock version 4. One updates it. Can the second still write with version 4?**

[Start with Warehouse Stock Cards →](https://www.buildround.in/paths/backend-system-design/example?lesson=inventory-ledger%2Fstock&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path)

[![Inventory Control in Learn mode](../../images/inventory-ledger.png)](https://www.buildround.in/projects?path=learn&module=inventory-ledger&utm_source=github&utm_medium=referral&utm_campaign=module_path)

## Mini-projects

| # | Mini-project | Question | Est. |
|---|---|---|---|
| 1 | [Warehouse Stock Cards](https://www.buildround.in/paths/backend-system-design/example?lesson=inventory-ledger%2Fstock&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path)<br>Composite keys | Can two warehouses share a product code safely? | 10 min |
| 2 | [Stock Adjustment Desk](https://www.buildround.in/paths/backend-system-design/example?lesson=inventory-ledger%2Ffloor&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path)<br>Balance constraints | What if the order exceeds the stock on hand? | 10 min |
| 3 | [Stock Count Revisions](https://www.buildround.in/paths/backend-system-design/example?lesson=inventory-ledger%2Fversion&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path)<br>Version numbers | Can a version change while the count stays the same? | 10 min |
| 4 | [Last Item Checkout](https://www.buildround.in/paths/backend-system-design/example?lesson=inventory-ledger%2Fconflict&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path)<br>Stale updates | Can two checkouts sell the last item? | 20 min |
| 5 | [Warehouse Audit Trail](https://www.buildround.in/paths/backend-system-design/example?lesson=inventory-ledger%2Faudit&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path)<br>Failed writes | What state survives a rejected adjustment? | 20 min |

## Final challenge

Two adjustments may target the same last unit of stock. Use an owner/SKU version to reject stale intent and a stock floor to prevent a valid version from creating a negative quantity.

### Interview follow-up

How would you check stock and version together when two workers reserve the last item?

**Open this module on BuildRound** · [Learn](https://www.buildround.in/projects?path=learn&module=inventory-ledger&utm_source=github&utm_medium=referral&utm_campaign=module_path) · [Practice](https://www.buildround.in/projects?path=practice&module=inventory-ledger&utm_source=github&utm_medium=referral&utm_campaign=module_path) · [Interview](https://www.buildround.in/projects?path=interview&module=inventory-ledger&utm_source=github&utm_medium=referral&utm_campaign=module_path)

[Account Recovery](../recovery-tokens/) · [All modules](../../README.md) · [Seat Reservations](../seat-reservations/)
