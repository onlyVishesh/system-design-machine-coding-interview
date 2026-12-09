# A 45-minute machine coding round

Spend five minutes clarifying the brief, 25 implementing, ten testing and five explaining the first change you would make in production.

Implement hold(seat, buyer, key), confirm(holdId) and availability(seat). Keep time in integer seconds. Return an explicit conflict instead of throwing for expected contention.

| Time | Command | Expected observation |
| --- | --- | --- |
| 0 | A holds C7 with key k | H1 expires at 300 |
| 1 | A retries k for C7 | Same H1 and deadline |
| 299 | B tries C7 | Conflict |
| 300 | B tries again with a fresh key | H2 expires at 600 |
| 301 | A confirms H1 | Rejected, H2 remains |
| 302 | B confirms H2 twice | One booking |

For a concurrency test, release two contenders together using a barrier. Assert exactly one success and check the stored owner. Repeating two sequential calls cannot prove atomicity.

## Score the evidence

Give yourself one point each for a clear expiry contract, a deterministic retry, a stale-confirmation test, a race test and an explanation of where the in-memory design fails across processes. Repeat the weakest part tomorrow.

## Try the same technique elsewhere

- URL shortener — inject a collision. Can an old link ever change destination?
- Key-value store — overwrite a key before its TTL. Can the previous expiry delete the new value?
- Pub/sub broker — lose an acknowledgement. Can a consumer process a redelivery safely?

For company preparation, compare the role description with the public [Amazon software development interview topics](https://www.amazon.jobs/content/en/how-we-hire/interview-prep/software-development-topics) or [Microsoft technical interview guidance](https://careers.microsoft.com/v2/global/en/technical-interviewing). Choose one follow-up to rehearse. These exercises are original practice prompts.
