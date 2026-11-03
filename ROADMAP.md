# How to practice

1. **Scope the problem.** Write one success case and one failure that would break the product. Name two things you will leave out.
2. **Draw the write path.** Mark the component that decides success. What happens if it commits but the reply disappears?
3. **Choose a data model.** Identify the unique key and explain which changes must be atomic.
4. **Implement one vertical slice.** Start with a failing boundary test. Control the clock and any source of randomness.
5. **Review your answer.** Trace the same input twice, explain the computational cost and identify the first bottleneck.

## Three routes through the material

- **Backend design** — Short links, quotas, ticket sales, notifications. For each, explain where stale reads are safe.
- **Object modeling** — Parking, checkout, elevators, lending. Identify who owns every transition and who can reject it.
- **Machine coding** — Expiring keys, subscription offsets, reconciliation. Write a command trace before choosing data structures.

For a 60-minute session, spend 5 minutes clarifying, 10 designing, 30 implementing, 10 testing and 5 explaining one tradeoff.

[Back to the index](README.md)
