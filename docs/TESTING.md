# Testing

What QA checks, and what must be true before a change is accepted.

## Critical workflows

Test each one in [WORKFLOWS.md](WORKFLOWS.md). At minimum:

- add a person, customer, supervisor and agent
- create a booking for each month option: 6, 8, 10, 14
- print the monthly sheet and the booking-dates table
- record a cash collection and a UPI collection
- correct a wrong collection
- close a booking at zero

## Edge cases

- part payment — balance drops, marker stays until missed months are covered
- short payment — counts as overdue
- 3 months with no payment — defaulter
- all missed months paid — markers clear
- overpayment — extra becomes credit; balance never negative
- last month — the full remaining amount is asked
- due day 29–31 in a shorter month — uses the last day
- zero, negative or future amounts — refused
- a UPI ID used twice — refused
- a collection dated before the booking — refused
- a closed booking — no new collection
- duplicate person — warning shows bookings and balance; Owner decides

## Permissions

- Owner: everything, including cancelling a collection
- Supervisor: own agents, sheets, recording collections
- Agent: no login; figures come from the printed sheet
- Only the Owner edits or cancels a collection

## Data integrity

- still owed never goes below zero
- commission recalculates after a correction
- markers recalculate after a correction
- phone 10 digits, PIN 6, Aadhaar 4
- down payment is not more than the final price

## Regression

After a rule change, re-check: booking totals, due this month, commission, markers, printed sheets.

## Known limitations

- no agent login
- no automated tests
- no backups or multi-device sync in the local MVP

## Reporting a bug

Use the issue template. Include the booking or collection number, what you expected, what happened, and a screenshot or a photo of the sheet.
