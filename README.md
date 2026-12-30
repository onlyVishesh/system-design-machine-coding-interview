[![BuildRound — Learn system design by building it. Learn, Practice and Interview.](images/buildround.jpg)](https://www.buildround.in/projects?path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path)

# System Design, LLD & Machine Coding Interview Practice

**DSA round cleared. Can you build a working feature in 45 minutes?**

Imagine you’re building a ticket booking service. A customer’s payment arrives after their seat hold expires. Someone else has already claimed the seat. What should your code do?

[Try the 45-minute mock interview](mock.md) or [start with a 5-minute Shopping Cart exercise on BuildRound](https://www.buildround.in/paths/backend-system-design/example?lesson=shopping-cart%2Freceipt&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path).

## Which round are you preparing for?

| Round | Start here | What to practice |
|---|---|---|
| Machine coding | [Seat reservations](mock.md) | Implement a hold, handle retries and test two buyers competing for one seat. |
| Low-level design (LLD) | [Shopping cart](low-level-design/shopping-cart/) | Decide which class owns the receipt and what happens when an item is removed and added again. |
| High-level design (HLD) | [URL shortener](high-level-design/url-shortener/) | Design the write path so two customers can’t claim the same custom alias. |

## Practice in the browser

I built [BuildRound](https://www.buildround.in/projects?path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path) so you can work through an example, write your implementation and run tests. Pick a starting point based on how much help you want.

| What do you want to do? | Try it with Rate Limiting |
|---|---|
| Understand a new concept with a worked example | [Learn →](https://www.buildround.in/projects?path=learn&module=rate-limiter&utm_source=github&utm_medium=referral&utm_campaign=module_path) |
| Implement one skill or tackle the full problem with optional hints | [Practice →](https://www.buildround.in/projects?path=practice&module=rate-limiter&utm_source=github&utm_medium=referral&utm_campaign=module_path) |
| Take a timed assessment with coaching hidden | [Interview →](https://www.buildround.in/projects?path=interview&module=rate-limiter&utm_source=github&utm_medium=referral&utm_campaign=module_path) |

[Compare the three modes](ROADMAP.md). You can go straight to Practice or Interview. The editor supports Python, TypeScript, Go, Java and C++.

## Six live modules

Select a diagram to try the first exercise on BuildRound. Select the module name to preview all the steps here.

| [![Shopping Cart concept diagram](images/diagrams/shopping-cart.svg)](https://www.buildround.in/paths/backend-system-design/example?lesson=shopping-cart%2Freceipt&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path)<br>**[Shopping Cart](modules/shopping-cart/)**<br>4 steps<br>[Start lesson →](https://www.buildround.in/paths/backend-system-design/example?lesson=shopping-cart%2Freceipt&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path) | [![URL Shortener concept diagram](images/diagrams/url-shortener.svg)](https://www.buildround.in/paths/backend-system-design/example?lesson=url-shortener%2Fissue&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path)<br>**[URL Shortener](modules/url-shortener/)**<br>5 steps<br>[Start lesson →](https://www.buildround.in/paths/backend-system-design/example?lesson=url-shortener%2Fissue&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path) |
|:---:|:---:|
| [![In-memory KV Store concept diagram](images/diagrams/in-memory-kv-store.svg)](https://www.buildround.in/paths/backend-system-design/example?lesson=in-memory-kv-store%2Fsettings&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path)<br>**[In-memory KV Store](modules/in-memory-kv-store/)**<br>6 steps<br>[Start lesson →](https://www.buildround.in/paths/backend-system-design/example?lesson=in-memory-kv-store%2Fsettings&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path) | [![Rate Limiting concept diagram](images/diagrams/rate-limiter.svg)](https://www.buildround.in/paths/backend-system-design/example?lesson=rate-limiter%2Fapi-token&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path)<br>**[Rate Limiting](modules/rate-limiter/)**<br>6 steps<br>[Start lesson →](https://www.buildround.in/paths/backend-system-design/example?lesson=rate-limiter%2Fapi-token&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path) |
| [![Inventory Control concept diagram](images/diagrams/inventory-ledger.svg)](https://www.buildround.in/paths/backend-system-design/example?lesson=inventory-ledger%2Fstock&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path)<br>**[Inventory Control](modules/inventory-ledger/)**<br>5 steps<br>[Start lesson →](https://www.buildround.in/paths/backend-system-design/example?lesson=inventory-ledger%2Fstock&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path) | [![Seat Reservations concept diagram](images/diagrams/seat-reservations.svg)](https://www.buildround.in/paths/backend-system-design/example?lesson=seat-reservations%2Fvenue&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path)<br>**[Seat Reservations](modules/seat-reservations/)**<br>7 steps<br>[Start lesson →](https://www.buildround.in/paths/backend-system-design/example?lesson=seat-reservations%2Fvenue&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path) |

## From one counter to a distributed rate limiter

A build script needs three files. Its API token has two slots. After the first download, what happens to the next two requests?

[![Interactive API token exercise with one spent slot, one free slot and a choice of predictions](images/api-token.png)](https://www.buildround.in/paths/backend-system-design/example?lesson=rate-limiter%2Fapi-token&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path)

| # | Mini-project | Skill | Est. |
|---|---|---|---|
| 1 | [Code Hosting API Token Limits](https://www.buildround.in/paths/backend-system-design/example?lesson=rate-limiter%2Fapi-token&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path) | Request budgets | 5 min |
| 2 | [Messenger OTP Sending Limits](https://www.buildround.in/paths/backend-system-design/example?lesson=rate-limiter%2Fotp&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path) | Fixed windows | 10 min |
| 3 | [Shared API Gateway](https://www.buildround.in/paths/backend-system-design/example?lesson=rate-limiter%2Fclients&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path) | Per-client counters | 15 min |
| 4 | [Photo App Login Attempt Limits](https://www.buildround.in/paths/backend-system-design/example?lesson=rate-limiter%2Flogin&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path) | Sliding windows | 20 min |
| 5 | [Maps API Plan Limits](https://www.buildround.in/paths/backend-system-design/example?lesson=rate-limiter%2Fmaps&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path) | Token buckets | 20 min |
| 6 | [Last Slot Checkout](https://www.buildround.in/paths/backend-system-design/example?lesson=rate-limiter%2Frace&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path) | Concurrent decisions | 30 min |

**Final challenge** · How would you stop two servers from spending the same allowance when the shared counter is unavailable?

[Practice Rate Limiting →](https://www.buildround.in/projects?path=practice&module=rate-limiter&utm_source=github&utm_medium=referral&utm_campaign=module_path) · [Read the design prompt](high-level-design/rate-limiter/)

## Full learning path

28 module outlines across six topics. **Preview** means the outline is available here and the interactive module is coming later.

### Service foundations

| Module | Mini-projects | Question to think about |
|---|---:|---|
| [Shopping Cart](modules/shopping-cart/) · [Live ↗](https://www.buildround.in/projects?path=learn&module=shopping-cart&utm_source=github&utm_medium=referral&utm_campaign=module_path) | 4 | A pen costs 30. You set its quantity to 2, then change it to 3. What’s the total? |
| [URL Shortener](modules/url-shortener/) · [Live ↗](https://www.buildround.in/projects?path=learn&module=url-shortener&utm_source=github&utm_medium=referral&utm_campaign=module_path) | 5 | A link expires at second 60. Someone opens it at exactly 60. Does the visit count? |
| [In-memory KV Store](modules/in-memory-kv-store/) · [Live ↗](https://www.buildround.in/projects?path=learn&module=in-memory-kv-store&utm_source=github&utm_medium=referral&utm_campaign=module_path) | 6 | A session expires at 10. You back it up at 8 and restore it at 12. Is it active? |
| [Rate Limiting](modules/rate-limiter/) · [Live ↗](https://www.buildround.in/projects?path=learn&module=rate-limiter&utm_source=github&utm_medium=referral&utm_campaign=module_path) | 6 | One request is allowed per fixed ten-second block starting at 0. Calls arrive at 9 and 10. How many pass? |

### Data models and queries

| Module | Mini-projects | Question to think about |
|---|---:|---|
| [Shipping Tariffs](modules/shipping-tariffs/) · Preview | 3 | Shipping costs 5 up to 2 kg and 8 up to 5 kg. What does a 2 kg parcel cost? |
| [Transaction Views](modules/transaction-view/) · Preview | 3 | You select debits, then refresh the bank feed. Which rows appear? |
| [Sales Analytics](modules/sales-analytics/) · Preview | 5 | A report includes days 3 through 5. A sale happens on day 5. Does it count? |
| [Preference Ranking](modules/preference-ranker/) · Preview | 5 | A restaurant lists the same preferred cuisine twice. How many bonuses apply? |

### Decision systems

| Module | Mini-projects | Question to think about |
|---|---:|---|
| [Return Risk Scoring](modules/return-risk-engine/) · Preview | 3 | A return scores exactly 70. Which risk band applies? |
| [Return Policies](modules/return-policy-evaluator/) · Preview | 4 | Two rules match. The first denies a return and the second allows it. What happens? |
| [Event Eligibility](modules/event-rule-engine/) · Preview | 4 | Two matching rules have priorities 3 and 1. Which wins? |
| [Feature Rollouts](modules/rollout-service/) · Preview | 5 | A feature goes to the first 25% of groups numbered 0 to 99. Is group 25 included? |

### Ownership and shared resources

| Module | Mini-projects | Question to think about |
|---|---:|---|
| [Private Collections](modules/private-collections/) · Preview | 4 | Two users name a shelf Travel. One clears it. How many shelves should change? |
| [Account Recovery](modules/recovery-tokens/) · Preview | 4 | Ben tries to use Ana’s fresh reset link. Can Ana still use it immediately afterward? |
| [Inventory Control](modules/inventory-ledger/) · [Live ↗](https://www.buildround.in/projects?path=learn&module=inventory-ledger&utm_source=github&utm_medium=referral&utm_campaign=module_path) | 5 | Two workers read stock version 4. One updates it. Can the second still write with version 4? |
| [Seat Reservations](modules/seat-reservations/) · [Live ↗](https://www.buildround.in/projects?path=learn&module=seat-reservations&utm_source=github&utm_medium=referral&utm_campaign=module_path) | 7 | A group requests three seats. One is taken. How many new seats are held? |

### Payments and ledgers

| Module | Mini-projects | Question to think about |
|---|---:|---|
| [Payment Drafts](modules/payment-draft-validator/) · Preview | 4 | The amount is zero and the payee is blank. Only the amount was edited. How many errors should appear? |
| [Account Payments](modules/account-payments/) · Preview | 4 | The same owner retries a payment with the same ID and amount but a different account. What is it? |
| [Loan Lifecycle](modules/loan-ledger/) · Preview | 5 | A borrower owes 60 and sends 61. How much remains due? |
| [Settlement Splitting](modules/settlement-splitter/) · Preview | 5 | Two partners each receive 50% of 101 cents, rounded down. How much is left? |
| [Payment Reconciliation](modules/payment-reconciler/) · Preview | 7 | A ledger lists A and B. The payment file lists B and C. Which ID is missing from the file? |
| [Scheduled Payments](modules/scheduled-ledger/) · Preview | 6 | A scheduled debit fails for lack of funds. You deposit money later. Does that debit run again? |
| [Exchange Routing](modules/exchange-router/) · Preview | 7 | Two routes pay the same amount. One takes two hops and one takes three. Which wins? |

### Queues and event delivery

| Module | Mini-projects | Question to think about |
|---|---:|---|
| [Image Job Scheduling](modules/transform-scheduler/) · Preview | 5 | A worker idles for five ticks. A new job needs three ticks. How much work remains when it arrives? |
| [Subscription Delivery](modules/subscription-inbox/) · Preview | 7 | Two readers receive a post. One marks it read. How many still have it unread? |
| [Publish and Subscribe](modules/pub-sub-broker/) · Preview | 7 | One of three subscribers has a full queue. How many receive the next publication? |
| [Tool Call Coordination](modules/tool-execution-coordinator/) · Preview | 6 | A completed tool call is repeated with the same ID and inputs. Is the budget charged again? |
| [Stack Trace Reconstruction](modules/stack-event-processor/) · Preview | 6 | Two profiler samples arrive at the same time. Should the second be accepted? |

## More interview prompts

| Round | Pick a problem |
|---|---|
| High-level design | [URL shortener](high-level-design/url-shortener/) · [Distributed rate limiter](high-level-design/rate-limiter/) · [Ticket booking](high-level-design/ticket-booking/) · [Notifications](high-level-design/notification-system/) |
| Low-level design | [Parking lot](low-level-design/parking-lot/) · [Shopping cart](low-level-design/shopping-cart/) · [Elevators](low-level-design/elevator-system/) · [Library management](low-level-design/library-management/) |
| Machine coding | [Key-value store](machine-coding/key-value-store/) · [Pub/sub broker](machine-coding/pub-sub-broker/) · [Payment reconciliation](machine-coding/payment-reconciler/) |

### Practice resources

| Goal | Start here |
| --- | --- |
| Turn a diagram into a failing test | [Seat hold experiment](practice-notes.md) · [Detailed design review](design.md) |
| Explain why a pattern fits | [Strategy, State, Adapter, Observer and Repository](design-patterns/) |
| Estimate peak traffic and storage | [Formula sheet](interview-cheatsheets/) · [Interactive calculators](https://www.buildround.in/tools) |
| Rehearse with a partner | [Company preparation](company-preparation/) · [Scored mock rounds](mock-interviews/) · [45-minute timer](https://www.buildround.in/tools#mock) |

[Explore the learning paths on BuildRound →](https://www.buildround.in/projects?path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path)

## Contribute a practice question

What follow-up made you rethink a design? [Suggest a practice question](https://github.com/onlyVishesh/system-design-machine-coding-interview/issues/new?template=practice-question.md) with a small example and the decision you want someone to explain.

If a prompt is unclear or a lesson opens the wrong exercise, [report a problem](https://github.com/onlyVishesh/system-design-machine-coding-interview/issues/new?template=lesson-feedback.md). Corrections are welcome as pull requests too.
