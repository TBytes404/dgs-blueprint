# Decisions

One entry per decision. Add new ones at the bottom. The date is when it was written down.

## 2026-11-28 — Requirements live in one place
`REQUIREMENTS.md` holds the rules; the other files follow it. Change the rule first.
Why: one source stops the documents drifting apart.

## 2026-11-28 — Still owed is saved on the booking
Saved and updated when a collection changes. A "Recheck balances" action can rebuild it from the collection list.
Why: fast screens, and the collection list stays the proof.

## 2026-11-28 — No future collections are created
A collection record exists only when money arrives. Future amounts are worked out when needed.
Why: part payments change the future automatically, and every record means real money.

## 2026-11-28 — Interest is calculated outside the system
The Owner works out the price after interest and types the final price.
Why: the interest policy is not the system's to decide.

## 2026-11-28 — Agents have no login
Collections are recorded from the signed paper sheet.
Why: keeps the tool simple for a local MVP.

## 2026-11-28 — Commission is fixed at 10%
10% of the money an agent collected in the month. The rate is not stored per month.
Why: the rate does not change, so there is nothing to store.
Replaced on 2026-12-23: commission tracking was removed.

## 2026-11-28 — Overdue and defaulter markers
Overdue when a due date passes unpaid; defaulter after 3 months with no payment. Markers clear only when all missed months are paid.
Why: a customer who never pays must be visible.
Replaced on 2026-12-23: one no-payment-this-month marker; the defaulter marker was dropped.

## 2026-11-28 — Months are 6, 8, 10 or 14
Each booking also has a monthly due day chosen by the Owner.

## 2026-11-28 — Overpayment becomes credit
Extra money is kept against the customer and comes off the next due. Still owed never goes below zero.
Why: overpayment happens; refusing it would block a real payment.
Replaced on 2026-12-23: an amount above still owed is refused; no credit is kept.

## 2026-11-28 — Collections are cancelled, not deleted
Owner only, reason required. The original stays marked cancelled; a new record replaces it. Balance, no-payment marker, collections under agents and customer outstanding recalculate.
Why: money records must stay explainable.

## 2026-11-28 — Data checks are part of the rules
See Rule 14 in `REQUIREMENTS.md`.
Why: wrong amounts, duplicate UPI IDs and future dates corrupt balances, markers and collections under agents.

## 2026-11-28 — Duplicate people need the Owner's call
Show the match, that person's bookings and what they still owe. The Owner decides whether to add.
Why: family members may share a phone, but a duplicate can also hide bad debt.

## 2026-11-28 — Short months use the last day
A due day of 29, 30 or 31 falls on the last day of a shorter month.
Why: no booking should lose a due date.

## 2026-11-28 — The monthly sheet shows money received
The sheet prints what each customer paid this month.
Why: agents have no login and work from paper.

## 2026-12-23 — One Owner account; no supervisors
Only the Owner signs in. Agents stay on paper. There is no Supervisor role or record.
Why: one person runs the book; staff access adds no value.

## 2026-12-23 — Series A–Z and automatic booking numbers
Each series has one agent and each agent has one series. The Owner assigns agents to series and chooses the series and agent for each booking. A booking number is the series letter plus the next number in that series, such as A-22; numbers are never reused.
Why: find bookings quickly and keep each series separate.

## 2026-12-23 — A new agent can take over a series
The Owner may assign a new agent to an existing series. It keeps its letter, bookings, history and numbering; the new agent collects its active bookings. Old collections stay with the agent who collected them.
Why: agent handover without rewriting records.

## 2026-12-23 — Customers are separate from series
A customer is not tied to a series and can have bookings in different series.
Why: a customer may buy from more than one agent.

## 2026-12-23 — No commission tracking
Commission is not calculated or shown. Collections are viewed under agents for oversight only.
Why: the client does not track commission in this system.

## 2026-12-23 — Fixed monthly installments
The installment is set at booking from the balance after down payment divided by the months, rounded to the nearest rupee. It stays fixed. First due date is in the month after booking. Any unpaid part is added to the next amount to collect.
Why: the customer tenure sheet stays stable and easy to explain.

## 2026-12-23 — Overpayments are refused
Money received cannot be more than still owed. No credit is kept. A larger payment up to still owed is recorded as one collection.
Why: removes credit tracking.

## 2026-12-23 — One no-payment marker; defaulter dropped
After the monthly due date passes, a booking is marked if nothing was paid that month. Any payment that month clears it. The separate defaulter marker was removed.
Why: simpler and matches what the Owner checks.

## 2026-12-23 — Discontinued bookings write off the remainder
Owner only, with a reason. The Owner may stop collecting after collecting what could be collected, or when the remainder is not worth pursuing. The booking leaves future sheets, refuses new collections, its unpaid remainder is written off and no longer counts as outstanding, and the record stays visible. A fully paid booking closes instead.
Why: closes uncollectible bookings without deleting history.

## 2026-12-23 — Customer outstanding shown in red on screen only
A customer is shown in red when their total still owed is above zero. Red is not printed. It is separate from the no-payment marker.
Why: a quick Owner signal without adding colour to paper sheets.

## 2026-12-23 — Collections record the collecting agent
Each collection records the agent who collected it. It starts as the booking series’s current agent; the Owner can choose another for an older paper sheet.
Why: collections under agents stay correct after a handover.

## 2026-12-23 — Customer tenure sheet printed at booking
The customer gets a sheet for the full tenure showing due dates and fixed installments. The agent updates payments and balance by hand.
Why: fixed installments make the printed schedule usable.
