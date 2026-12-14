# From diagram to executable test

I am working on BuildRound to make it easier to rehearse the step between explaining an architecture and implementing one part of it. Here is the experiment behind the project.

Take the last-seat design. Draw a box around the booking service and leave every other service outside the exercise. Feed it these commands.

| Command | Expected result | What it tests |
| --- | --- | --- |
| Hold C7 for Ana | Return H1 | A hold has its own identity |
| Advance the clock to expiry | C7 becomes claimable | Boundary semantics |
| Hold C7 for Ben | Return H2 | A seat can change hands |
| Confirm H1 | Reject, leave H2 intact | Stale callbacks cannot steal ownership |

A useful practice workspace should let you keep the diagram, run the trace and compare the result to your original assumption. You can also do this on paper. Hide the expected column and predict the state after each command.

[Read the full ticket problem](high-level-design/ticket-booking/)

[Development notes](progress.md)
