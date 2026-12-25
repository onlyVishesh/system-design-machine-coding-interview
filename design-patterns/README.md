# Design patterns you can justify

Before naming a pattern, explain which requirement changed. A parking lot with one flat price can start with a function. A lot with weekday rates, event rates and validated tickets needs a way to choose a rule.

| Change | Pattern | Contract | Failure to test |
| --- | --- | --- | --- |
| Add a weekend tariff | Strategy | quote(ticket, exitTime) returns minor units | The same inputs produce different totals on retry |
| Prevent an elevator moving with its doors open | State | transition(state, event) returns a valid next state or rejects | A move event while open changes the floor |
| Support a second email provider | Adapter | send(intent) returns accepted, retryable or rejected | A timeout is mistaken for a definite failure |
| Notify several readers of one event | Observer | subscribe and unsubscribe by identity | A callback removes another callback during dispatch |
| Save a booking independently of storage choice | Repository | claim(seat, expectedVersion) succeeds once | Two writers both succeed |

## Interview prompt · pricing strategies

A car stays 61 minutes. The ordinary tariff charges 200 cents per started hour. A special event costs 350 cents for the entire stay.

Which price applies if the same ticket is closed again after the event ends? Where should that decision live?

**Exercise** · Change the [shopping cart](../low-level-design/shopping-cart/) so that discounts can be reordered. Find a basket where a fixed discount and a percentage discount do not commute.

[Practice Shopping Cart on BuildRound](https://www.buildround.in/projects?path=practice&module=shopping-cart&utm_source=github&utm_medium=referral&utm_campaign=module_path) · [All lessons](../README.md)
