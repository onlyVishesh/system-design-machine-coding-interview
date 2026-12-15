# Design patterns you can justify

Before naming a pattern, explain which requirement changed. A parking lot with one flat price can start with a function. A lot with weekday rates, event rates and validated tickets needs a way to choose a rule.

| Change | Pattern | Contract | Failure to test |
| --- | --- | --- | --- |
| Add a weekend tariff | Strategy | quote(ticket, exitTime) returns minor units | The same inputs produce different totals on retry |
| Prevent an elevator moving with its doors open | State | transition(state, event) returns a valid next state or rejects | A move event while open changes the floor |
| Support a second email provider | Adapter | send(intent) returns accepted, retryable or rejected | A timeout is mistaken for a definite failure |
| Notify several readers of one event | Observer | subscribe and unsubscribe by identity | A callback removes another callback during dispatch |
| Save a booking independently of storage choice | Repository | claim(seat, expectedVersion) succeeds once | Two writers both succeed |

## Worked example · pricing strategies

A car stays 61 minutes. The ordinary tariff charges 200 cents per started hour. A special event costs 350 cents for the entire stay.

```text
ordinary(minutes) = 200 × max(1, ceil(minutes / 60))
event(minutes)    = 350
close(ticket, tariff) = store receipt once using tariff(ticket.minutes)
```

The two quotes are 400 and 350 cents. Close the ticket under the event tariff. Retry after the event ends. The saved receipt must still say 350. The strategy calculates a price. The ticket service owns idempotency.

**Exercise** · Change the [shopping cart](../low-level-design/shopping-cart/) so that discounts can be reordered. Find a basket where a fixed discount and a percentage discount do not commute.

[Practice Shopping Cart on BuildRound](https://www.buildround.in/?detail=shopping-cart) · [All lessons](../README.md)
