[All lessons](../../README.md) / Low-level design (LLD) / 06

# Shopping cart

**[Practice now on BuildRound · Shopping Cart ↗](https://www.buildround.in/?detail=shopping-cart)**  ·  [Read the project guide](https://www.buildround.in/guides/shopping-cart)

Medium · 45 min  ·  Python, Java, Go, C++ or TypeScript

> **What changes when a line item disappears?**
> Remove a product, add it again and check its position and subtotal. Extend the model with discounts on paper.

[![Shopping Cart concept diagram on BuildRound](../../images/diagrams/shopping-cart.svg)](https://www.buildround.in/?detail=shopping-cart)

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

## Practice on BuildRound

**[Open Shopping Cart ↗](https://www.buildround.in/?detail=shopping-cart)** · [Examples and requirements](https://www.buildround.in/guides/shopping-cart)

[![Shopping Cart assignment and deliverables from BuildRound](../../images/briefs/shopping-cart.png)](https://www.buildround.in/?detail=shopping-cart)

Use the project brief for the exact input format and grading rules. The worked example above is an independent interview exercise.

---

[All lessons](../../README.md) · [Next · Elevator system →](../../low-level-design/elevator-system/)
