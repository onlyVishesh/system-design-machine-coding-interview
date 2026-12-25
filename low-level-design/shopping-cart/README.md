[All lessons](../../README.md) / Low-level design (LLD) / 06

# Shopping cart

> **What changes when a line item disappears?**
> Remove a product, add it again and check its position and subtotal. Extend the model with discounts on paper.

[Start with Corner Shop Receipt →](https://www.buildround.in/paths/backend-system-design/example?lesson=shopping-cart%2Freceipt&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path)

## Learning path · Shopping Cart

| # | Mini-project | Skill | Est. |
|---|---|---|---|
| 1 | [Corner Shop Receipt](https://www.buildround.in/paths/backend-system-design/example?lesson=shopping-cart%2Freceipt&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path) | Line totals | 5 min |
| 2 | [Grocery Cart Editor](https://www.buildround.in/paths/backend-system-design/example?lesson=shopping-cart%2Fline-edits&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path) | Update by product code | 10 min |
| 3 | [Bookshop Basket](https://www.buildround.in/paths/backend-system-design/example?lesson=shopping-cart%2Freorder&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path) | Remove and reinsert | 10 min |
| 4 | [Checkout Preview](https://www.buildround.in/paths/backend-system-design/example?lesson=shopping-cart%2Fsnapshot&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path) | Independent copies | 15 min |

[![Shopping Cart concept diagram on BuildRound](../../images/diagrams/shopping-cart.svg)](../../modules/shopping-cart/)

## Problem statement

Calculate a basket total when item discounts and a basket coupon apply in a specified order.

## Functional requirements

- Add items, change quantity and remove a line at zero.
- Apply line discounts before the basket coupon.
- Return a breakdown with the total.

## Non-functional requirements

- Use integer minor units and deterministic rounding.
- A repeat quote must not mutate the basket.

## Architecture diagram

```mermaid
flowchart LR
    Cart --> Lines[Line items]
    Cart --> Pricing --> Discounts
    Pricing --> Quote[Immutable quote]
```

## Interview follow-up questions

- What should happen if a price changes during checkout?
- How would you test that a full refund sums to exactly the amount charged?

[Learn](https://www.buildround.in/projects?path=learn&module=shopping-cart&utm_source=github&utm_medium=referral&utm_campaign=module_path) · [Practice](https://www.buildround.in/projects?path=practice&module=shopping-cart&utm_source=github&utm_medium=referral&utm_campaign=module_path) · [Interview](https://www.buildround.in/projects?path=interview&module=shopping-cart&utm_source=github&utm_medium=referral&utm_campaign=module_path)

---

[All lessons](../../README.md) · [Next · Elevator system →](../../low-level-design/elevator-system/)
