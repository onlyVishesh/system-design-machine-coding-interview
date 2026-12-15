# System Design Interview Preparation

**[Practice now on BuildRound ↗](https://www.buildround.in/)**  ·  [Roadmap](ROADMAP.md)  ·  [Mock interviews](mock-interviews/)  ·  [Practice tools](https://www.buildround.in/tools)

Two people click **Book** on the last seat. One payment arrives late. Who gets the ticket?

[Draw the booking flow](high-level-design/ticket-booking/) → [test the boundary](mock.md) → [try Seat Reservations](https://www.buildround.in/?detail=seat-reservations)

[![Three BuildRound projects showing a rate limiter, URL shortener and key-value store](images/projects.png)](https://www.buildround.in/)

## Choose your round

The 11 lessons below include architecture diagrams, worked examples and interview questions. The time boxes are for the lessons. Each linked BuildRound project has its own brief, runtime choices and tests.

### High-level design (HLD)

| Lesson | Interview question | Time box | BuildRound project |
| --- | --- | --- | --- |
| [URL shortener](high-level-design/url-shortener/) | What if two links claim the same alias? | Medium · 45 min | [URL Shortener ↗](https://www.buildround.in/?detail=url-shortener) |
| [Distributed rate limiter](high-level-design/rate-limiter/) | Can three requests pass a two-request limit? | Easy · 60 min | [Rate Limiter ↗](https://www.buildround.in/?detail=rate-limiter) |
| [Ticket booking](high-level-design/ticket-booking/) | Who gets the last seat? | Hard · 60 min | [Seat Reservations ↗](https://www.buildround.in/?detail=seat-reservations) |
| [Notification system](high-level-design/notification-system/) | How do you keep a slow subscriber from blocking others? | Medium · 50 min | [Pub/Sub Broker ↗](https://www.buildround.in/?detail=pub-sub-broker) (related) |

### Low-level design (LLD)

| Lesson | Interview question | Time box | BuildRound project |
| --- | --- | --- | --- |
| [Parking lot](low-level-design/parking-lot/) | Can two gates assign one space? | Medium · 45 min | [Seat Reservations ↗](https://www.buildround.in/?detail=seat-reservations) (related) |
| [Shopping cart](low-level-design/shopping-cart/) | What changes when a line item disappears? | Medium · 45 min | [Shopping Cart ↗](https://www.buildround.in/?detail=shopping-cart) |
| [Elevator system](low-level-design/elevator-system/) | When should a car reverse direction? | Hard · 60 min | [Pixel Job Scheduler ↗](https://www.buildround.in/?detail=transform-scheduler) (related) |
| [Library management](low-level-design/library-management/) | Can one return release two copies? | Medium · 45 min | [Inventory Ledger ↗](https://www.buildround.in/?detail=inventory-ledger) (related) |

### Machine coding

| Lesson | Interview question | Time box | BuildRound project |
| --- | --- | --- | --- |
| [In-memory key-value store](machine-coding/key-value-store/) | Can an old timer delete a new value? | Medium · 45 min | [In-memory KV Store ↗](https://www.buildround.in/?detail=in-memory-kv-store) |
| [Pub/sub broker](machine-coding/pub-sub-broker/) | What if an acknowledgement disappears? | Hard · 60 min | [Pub/Sub Broker ↗](https://www.buildround.in/?detail=pub-sub-broker) |
| [Payment reconciler](machine-coding/payment-reconciler/) | Is a duplicate payment always a retry? | Hard · 60 min | [Payment Reconciler ↗](https://www.buildround.in/?detail=payment-reconciler) |

## Prepare for the interview

| Goal | Start here |
| --- | --- |
| Turn a diagram into a failing test | [Seat hold experiment](practice-notes.md) · [Detailed design review](design.md) |
| Explain why a pattern fits | [Strategy, State, Adapter, Observer and Repository](design-patterns/) |
| Estimate peak traffic and storage | [Formula sheet](interview-cheatsheets/) · [Interactive calculators](https://www.buildround.in/tools) |
| Rehearse with a partner | [Company preparation](company-preparation/) · [Scored mock rounds](mock-interviews/) · [45-minute timer](https://www.buildround.in/tools#mock) |

## Inside BuildRound

Choose from [28 projects](https://www.buildround.in/guides), sketch your design and implement it in Python, TypeScript, Go, Java or C++. Run the public checks, submit your solution and review the results.

<details>
<summary>See the project catalog</summary>

[![BuildRound project catalog with search and filters](images/catalog.png)](https://www.buildround.in/)

</details>

**[Try the Rate Limiter project ↗](https://www.buildround.in/?detail=rate-limiter)** · [Compare fixed windows and token buckets](high-level-design/rate-limiter/)
