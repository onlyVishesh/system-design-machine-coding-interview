# System Design Interview Preparation — HLD, LLD, Machine Coding and Design Patterns

**[Practice now on BuildRound →](https://www.buildround.in/guides?utm_source=github&utm_medium=referral&utm_campaign=practice_repo)** · Choose from 28 projects, write code in your browser and run tests.

What happens if two buyers claim the last seat at exactly the same time? A diagram can show where the request goes. A test can show whether the seat changes hands twice. Practice both.

Start with the [roadmap](ROADMAP.md). Each lesson includes a diagram, a small trace you can work through by hand and questions to ask a partner. The targets and examples are interview assumptions, not production benchmarks.

## High-level design (HLD)

- [URL shortener](high-level-design/url-shortener/) · Medium · 45 min
- [Distributed rate limiter](high-level-design/rate-limiter/) · Easy · 60 min
- [Ticket booking](high-level-design/ticket-booking/) · Hard · 60 min
- [Notification system](high-level-design/notification-system/) · Medium · 50 min

## Low-level design (LLD)

- [Parking lot](low-level-design/parking-lot/) · Medium · 45 min
- [Shopping cart](low-level-design/shopping-cart/) · Medium · 45 min
- [Elevator system](low-level-design/elevator-system/) · Hard · 60 min
- [Library management](low-level-design/library-management/) · Medium · 45 min

## Machine coding

- [In-memory key-value store](machine-coding/key-value-store/) · Medium · 45 min
- [Pub/sub broker](machine-coding/pub-sub-broker/) · Hard · 60 min
- [Payment reconciler](machine-coding/payment-reconciler/) · Hard · 60 min

## Review material

- [Design patterns with a pricing example](design-patterns/)

- [From diagram to executable test](practice-notes.md)
- [Company preparation and original rehearsals](company-preparation/)
- [Capacity formulas and code review checklist](interview-cheatsheets/)
- [Two mock interviews and scoring rubrics](mock-interviews/)

## Practice on BuildRound

I built [BuildRound](https://www.buildround.in/?utm_source=github&utm_medium=referral&utm_campaign=practice_repo) to connect system design decisions with working code. [Browse 28 projects](https://www.buildround.in/guides), sketch a design, implement it in Python, Java, Go, C++ or TypeScript and review the test results.

Start with the [rate limiter](https://www.buildround.in/guides/rate-limiter). Predict which requests will pass before running your implementation. Then change just one timestamp and explain the difference.

The lessons here are independent exercises. Parking, elevators, library management and notifications link to related projects that isolate one part of the design.

![BuildRound practice catalog](images/catalog.png)

![Project selection on BuildRound](images/projects.png)

[Try the capacity, caching and sharding experiments](design.md#three-experiments-to-run-before-the-mock) · [Start a timed mock](https://www.buildround.in/tools#mock)

---

The original 44 commits were assembled on December 15, 2026, with dates assigned to show the teaching sequence.
