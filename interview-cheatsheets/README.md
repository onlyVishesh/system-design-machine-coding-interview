# Interview reference sheet

## Capacity

| Quantity | Calculation | Example |
| --- | --- | --- |
| Average requests/s | requests per day ÷ 86,400 | 8.64 million/day → 100/s |
| Peak requests/s | average × burst factor | 100 × 8 → 800/s |
| Payload bandwidth | responses/s × bytes × 8 | 800 × 25,000 × 8 → 160 Mbps |
| Replicated storage | writes/day × bytes × days × copies | 1 million × 500 × 30 × 3 → 45 GB |
| Average concurrency | stable throughput × mean time in seconds | 100/s × 0.2 s → 20 |

GB and Mbps use decimal units. Add overhead for indexes, protocol headers, backups and headroom separately.

## Questions to ask at the whiteboard

- **Cache** · How stale can a read be? Can an in-flight miss repopulate a deleted value?
- **Queue** · Who owns a message when the consumer crashes before acknowledgement?
- **Database** · Which constraint rejects the second writer? Is the failure observable to callers?
- **Retry** · Does the key identify the user and request? What if the payload changes under the same key?
- **Time** · Who owns the clock? What happens exactly at the deadline?

## Code review in two minutes

Test empty input, one item, duplicate commands, out-of-order events, the exact boundary and two actors racing. State time and space complexity, including any sort performed for deterministic output.

[Problem index](../README.md)

[Try the capacity calculator](https://www.buildround.in/tools) · [Experiment with sharding](https://www.buildround.in/tools#sharding)
