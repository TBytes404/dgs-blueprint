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
Supervisors record collections from the signed paper sheet.
Why: keeps the tool simple for a local MVP.

## 2026-11-28 — Commission is fixed at 10%
10% of the money an agent collected in the month. The rate is not stored per month.
Why: the rate does not change, so there is nothing to store.

## 2026-11-28 — Overdue and defaulter markers
Overdue when a due date passes unpaid; defaulter after 3 months with no payment. Markers clear only when all missed months are paid.
Why: a customer who never pays must be visible.

## 2026-11-28 — Months are 6, 8, 10 or 14
Each booking also has a monthly due day chosen by the Owner.

## 2026-11-28 — Overpayment becomes credit
Extra money is kept against the customer and comes off the next due. Still owed never goes below zero.
Why: overpayment happens; refusing it would block a real payment.

## 2026-11-28 — Collections are cancelled, not deleted
Owner only, reason required. The original stays marked cancelled; a new record replaces it. Balance, commission and markers recalculate.
Why: money records must stay explainable.

## 2026-11-28 — Data checks are part of the rules
See Rule 10 in `REQUIREMENTS.md`.
Why: wrong amounts, duplicate UPI IDs and future dates corrupt balances and commission.

## 2026-11-28 — Duplicate people need the Owner's call
Show the match, that person's bookings and what they still owe. The Owner decides whether to add.
Why: family members may share a phone, but a duplicate can also hide bad debt.

## 2026-11-28 — Short months use the last day
A due day of 29, 30 or 31 falls on the last day of a shorter month.
Why: no booking should lose a due date.

## 2026-11-28 — The monthly sheet shows money received, not commission
The sheet prints what each customer paid this month. The agent works out 10% themselves.
Why: the rate is fixed, and agents have no login.
