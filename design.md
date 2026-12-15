# Design review • the last seat

## High-level design

A ticket launch gets 120,000 visitors over 60 seconds. Each reads the map three times and one in four tries a hold. That is 6,000 map reads/s and 500 hold attempts/s on average during the launch. What if every attempt targets the same seat?

Serve a cached map for browsing. Treat it as a hint. Send hold requests to the booking service and make one conditional write on (show, seat) in the primary database. A read followed by an unconditional update can sell the seat twice.

1. Claim only an available seat or an expired hold. Use database time for the decision. Return a fresh hold ID and expiry.
2. Record the idempotency key, request fingerprint and outcome in the same transaction. Scope the key to the buyer. Reject reuse with different input.
3. Confirm only the matching unexpired hold. Record the provider event ID once. A late payment for a superseded hold needs reconciliation, never a change of owner.
4. Publish confirmed bookings through an outbox. Consumers deduplicate by event ID. A broker outage delays notifications without rolling back a sale.

**Follow-up** · For adjacent seats, lock rows in a consistent order and commit the group together. What happens to throughput when one group is contended?

## Low-level design

| Current state | Event | Rule | Result |
| --- | --- | --- | --- |
| Free | hold | authenticated buyer | Held |
| Held | confirm | matching hold and now < deadline | Sold |
| Held | new hold | now >= deadline | Held with fresh ID |
| Held | release | matching owner and hold | Free |
| Sold | new hold | always | Conflict |

Keep the transition rules in a small domain object. Inject a clock for deterministic tests. A Repository can implement conditional writes. A payment Adapter translates provider responses. Introduce a pricing Strategy only when prices actually vary. Ask which dependency each abstraction lets you replace.

## Estimation cheat sheet

- Average requests/s = daily requests ÷ 86,400. Estimate burst traffic separately.
- Decimal Mbps = responses/s × bytes per response × 8 ÷ 1,000,000.
- Raw storage = writes/s × seconds retained × bytes per write. Budget separately for replicas, indexes and backups.
- Stable average in-flight requests ≈ throughput × mean latency in seconds. A p99 latency cannot substitute for the mean.

## Three experiments to run before the mock

Open the [BuildRound practice tools](https://www.buildround.in/tools?utm_source=github&utm_medium=referral&utm_campaign=design_lab). Write down a prediction first.

1. Set the peak multiplier to ten. With 864,000 daily reads and 25,000 bytes per response, expect 100 peak reads per second and 20 Mbps. Which input changes retained storage?
2. Compare LRU and LFU for A A B C A B with two slots. Both policies miss on C. Only LFU preserves A because its resident count is two. Which policy would age out an old popular key sooner?
3. Use [the sharding experiment](https://www.buildround.in/tools#sharding) to add a fifth server. Compare one virtual node to 64. Explain why distributing seat IDs evenly cannot fix a spike in demand for one seat.

Finish with the [45-minute mock timer](https://www.buildround.in/tools#mock). Record one decision you could defend with a number and one assumption that needs a load test.
