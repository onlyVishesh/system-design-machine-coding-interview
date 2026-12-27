# Mock interviews

## Round one · 45 minutes of machine coding

Give the candidate the [seat reservation brief](../mock.md). Hide the expected trace for the first 25 minutes. At minute 30, ask what happens if the buyer retries after the server commits but before the response arrives.

## Round two · 60 minutes of system design

Give only this prompt to begin. A stadium releases tickets at noon. Design a waiting room and a booking service.

| Minute | Interviewer prompt | Evidence to look for |
| --- | --- | --- |
| 0 | What would you ask the product owner? | Fairness, hold duration and capacity |
| 10 | 120,000 people arrive in 60 seconds. | 2,000 arrivals/s and a separate estimate for refreshes |
| 20 | Most visitors want one section. | Distinction between cached availability and authoritative inventory |
| 35 | The payment callback arrives late. | Conditional confirmation and reconciliation |
| 50 | The broker stops acknowledging events. | Durable outbox, retries and bounded backlog |

Score each row from zero to two. Zero means missed, one means explained after prompting, two means independently demonstrated. Pick the lowest row and repeat it with a different failure.

[Detailed solution](../design.md) · [Problem index](../README.md)

[Open Seat Reservations](https://www.buildround.in/projects?path=interview&module=seat-reservations&utm_source=github&utm_medium=referral&utm_campaign=module_path) · [Start the interview timer](https://www.buildround.in/tools#mock)
