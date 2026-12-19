[Learning path](../../README.md) / Ownership and shared resources

# Seat Reservations

**A group requests three seats. One is taken. How many new seats are held?**

[Start with Cinema Seating Chart →](https://www.buildround.in/paths/backend-system-design/example?lesson=seat-reservations%2Fvenue&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path)

[![Seat Reservations in Learn mode](../../images/seat-reservations.png)](https://www.buildround.in/projects?path=learn&module=seat-reservations&utm_source=github&utm_medium=referral&utm_campaign=module_path)

## Mini-projects

| # | Mini-project | Question | Est. |
|---|---|---|---|
| 1 | [Cinema Seating Chart](https://www.buildround.in/paths/backend-system-design/example?lesson=seat-reservations%2Fvenue&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path)<br>Seat numbering | Is seat 6 valid in a five-seat theater? | 5 min |
| 2 | [Cinema Seat Holds](https://www.buildround.in/paths/backend-system-design/example?lesson=seat-reservations%2Fhold&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path)<br>Temporary ownership | Can a second buyer hold the same seat? | 10 min |
| 3 | [Group Ticket Desk](https://www.buildround.in/paths/backend-system-design/example?lesson=seat-reservations%2Fgroup&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path)<br>Atomic allocation | What if one seat in a group is taken? | 15 min |
| 4 | [Booking Countdown](https://www.buildround.in/paths/backend-system-design/example?lesson=seat-reservations%2Ftimeout&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path)<br>Hold expiry | Who owns the seat at the deadline? | 15 min |
| 5 | [Ticket Confirmation](https://www.buildround.in/paths/backend-system-design/example?lesson=seat-reservations%2Fconfirm&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path)<br>Permanent bookings | What happens if confirmation arrives twice? | 15 min |
| 6 | [Box Office Cancellations](https://www.buildround.in/paths/backend-system-design/example?lesson=seat-reservations%2Fcancel&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path)<br>Hold lifecycle | Can you cancel the same booking twice? | 15 min |
| 7 | [Booking Clock Replay](https://www.buildround.in/paths/backend-system-design/example?lesson=seat-reservations%2Fclock&path=learn&utm_source=github&utm_medium=referral&utm_campaign=module_path)<br>Time validation | Can a failed request move the booking clock? | 20 min |

## Final challenge

A group must obtain every requested seat or none. Model temporary holds, permanent confirmations and cancellation while making expiry and logical-time advancement explicit.

### Interview follow-up

How would you resolve a confirmation and an expiry arriving at the same instant?

**Open this module on BuildRound** · [Learn](https://www.buildround.in/projects?path=learn&module=seat-reservations&utm_source=github&utm_medium=referral&utm_campaign=module_path) · [Practice](https://www.buildround.in/projects?path=practice&module=seat-reservations&utm_source=github&utm_medium=referral&utm_campaign=module_path) · [Interview](https://www.buildround.in/projects?path=interview&module=seat-reservations&utm_source=github&utm_medium=referral&utm_campaign=module_path)

[Inventory Control](../inventory-ledger/) · [All modules](../../README.md) · [Payment Drafts](../payment-draft-validator/)
