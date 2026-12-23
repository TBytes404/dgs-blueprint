# Testing

What QA checks, and what must be true before a change is accepted.

## Critical workflows

Test each one in [WORKFLOWS.md](../WORKFLOWS.md). At minimum:

- add a person, customer and agent to a series
- assign a new agent to an existing series
- create a booking and print the customer tenure sheet
- create a booking for each month option: 6, 8, 10, 14
- print the monthly sheet and the booking-dates table
- record a cash collection and a UPI collection
- view collections under each agent
- correct a wrong collection
- view customers with outstanding in red
- discontinue a booking and close a booking at zero

## Edge cases

- fixed installment — stays the same after a part payment
- part payment — balance drops, unpaid part is added to the next amount to collect, and the month’s marker clears
- short payment — no marker once any payment is made that month
- nothing paid after the due date — **No payment this month** marker appears
- payment later in the same month — marker clears
- payment before the due date — no marker
- no separate Defaulter marker
- first due date — in the month after booking
- due day 29–31 in a shorter month — uses the last day
- last month — the full remaining amount is asked
- overpayment — an amount more than still owed is refused
- larger payment up to still owed — accepted as one collection, no credit kept
- zero, negative or future amounts — refused
- a UPI ID used twice — refused
- a collection dated before the booking — refused
- a closed booking — no new collection
- a discontinued booking — no new collection, leaves sheets, unpaid remainder written off and not shown as outstanding
- duplicate person — warning shows bookings and balance; Owner decides
- customer can have bookings in different series
- series change — booking numbers continue; old collections stay with the old collecting agent

## Permissions

- Owner: only account, does everything
- No supervisor role or record
- Agent: no login; figures and updates come from paper
- Only the Owner records, corrects, cancels or discontinues

## Data integrity

- still owed never goes below zero
- received amount never goes above still owed
- booking numbers are automatic, never reused and continue after an agent change
- fixed installment follows the booking amount and rounds to the nearest rupee
- no-payment marker recalculates after a correction or cancellation
- collections under agents recalculate after a correction or cancellation
- customer red outstanding recalculates after a correction or cancellation
- no commission calculations
- phone 10 digits, PIN 6, Aadhaar 4
- down payment is not more than the final price

## Regression

After a rule change, re-check: booking totals, fixed installment, unpaid carry-forward, no-payment marker, collections under agents, customer red outstanding, printed sheets.

## Known limitations

- no agent login
- customer tenure sheet is updated by hand
- no automated tests
- no backups or multi-device sync in the local MVP

## Reporting a bug

Use the issue template. Include the booking or collection number, what you expected, what happened, and a screenshot or a photo of the sheet.
