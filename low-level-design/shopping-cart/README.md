# Shopping cart

**Medium · 45 minutes**

Implementation languages — Python, Java, Go, C++ or TypeScript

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

## Design considerations

Keep quantities on cart lines and prices in a versioned price list. Apply discount strategies to a fresh subtotal. Round down each discount in cents, and cap the final discount at the amount still due.

For returns, allocate a basket coupon across eligible lines proportionally. Distribute leftover cents by largest remainder, breaking ties by stable line ID.

## Sample inputs and outputs

```text
two items at 501 cents each → 1002
10 percent line discount → subtract 100
200 cent coupon → total 702
quote again → total 702
```

## Interview follow-up questions

- What should happen if a price changes during checkout?
- How would you test that a full refund sums to exactly the amount charged?

[Return to the problem index](../../README.md)

## Practice

[Practice this topic on BuildRound](https://www.buildround.in/guides/shopping-cart). Use the project brief for the exact implementation contract.
