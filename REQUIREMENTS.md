# DGS — Requirements

What the system must do, in plain words.

- Pictures and examples: [VISUALS.md](VISUALS.md)
- Step-by-step work: [WORKFLOWS.md](WORKFLOWS.md)

If a rule changes, change it here first, then update the other two.

---

## 1. Who does what

- **Owner** — adds customers, supervisors and bookings; adds an agent under any supervisor; works out the price after interest and types it in; picks the monthly due date; is the **only** person who fixes or cancels a collection; sees the dashboard; receives UPI money.
- **Supervisor** — adds **their own** agents; prints the monthly collection sheet and the booking-dates table; takes cash from agents; records collections, including UPI transaction IDs.
- **Agent** — **no system login**. Works from the printed sheet, collects cash or asks the customer to pay the Owner by UPI, writes the UPI transaction ID on the sheet, signs it and hands it back.
- **Customer** — buys items and pays every month.

The system gives every record a number so we can find it again.

---

## 2. What we keep

### Person

One entry per human. Written once, used for customers, agents and supervisors.

- name
- address
- landmark — the shop, corner or nearby house that helps someone find them
- PIN code
- phone
- date of birth
- last 4 digits of Aadhaar
- duplicate check — warns when name + date of birth + last 4 digits already exist

### Customer

- the person
- active or closed
- defaulter marker — set after 3 months with no payment

### Booking — one sale

- customer
- the agent who will collect
- items bought
- final price — the Owner adds interest, works out the amount and types it in. The system does **not** calculate interest.
- down payment paid on day one
- number of months: 6, 8, 10 or 14
- date of sale
- monthly due date — the day of the month, chosen by the Owner
- still owed
- overdue marker — set when a due date passes and that month is not fully paid

### Collection — one payment received

- booking
- date the money came in
- what we expected this month
- what we actually got
- how it was paid: Cash or UPI
- UPI transaction ID — written on the paper sheet by the agent, typed in by the Supervisor
- the agent who collected it

### Agent

- the person
- their supervisor

### Supervisor

- the person

### Commission

- month
- agent
- amount earned at 10% — the rate is fixed
- yearly 0.5% bonus — mentioned, not agreed (Section 4)

---

## 3. Rules

1. **Still owed** = final price − down payment − all money received so far.
2. **Due this month** = still owed ÷ months left. Round to the nearest rupee. In the last month, ask for whatever is left.
3. **Commission** = 10% of the money an agent collected that month. The rate is fixed. The 0.5% yearly bonus is not agreed, so leave it out.
4. **Overdue** — the monthly due date passes and that month is not fully paid. A short payment still counts.
5. **Defaulter** — 3 months pass with no payment at all.
6. **Clearing markers** — only when all missed months are paid. A part payment that does not cover them leaves the markers on.
7. **Part payments** are allowed. The unpaid part stays in still owed and spreads into later months.
8. **Interest** is worked out by the Owner outside the system. Only the final price goes in.
9. **Overpayment** — the extra becomes credit for that customer and comes off the next amount due. Still owed never goes below zero.
10. **Data integrity** — the system refuses:
    - money received of zero or less
    - no payment method
    - UPI without a transaction ID, or a transaction ID already used
    - a date in the future, or before the booking date
    - still owed below zero
    - a final price of zero or less, or a down payment larger than the final price
    - months other than 6, 8, 10 or 14
    - a phone number that is not 10 digits, a PIN that is not 6, or an Aadhaar entry that is not 4
11. **Due day** — if the chosen day does not exist in a month, use that month's last day.
12. **Duplicate person** — warn when name + date of birth + last 4 digits, or phone, matches someone already saved. Show how many bookings that person has and how much they still owe. The Owner decides whether to add.
13. **Corrections** — Owner only, with a reason. Cancel the wrong collection — it stays in the records, marked cancelled — then record a new one. Still owed, commission and markers are recalculated.
14. **Closed booking** — no new collection.

---

## 4. To confirm with client

- **0.5% yearly bonus** — 0.5% of what, and when is it paid? Until agreed, commission stays at 10%.
- **Advance payments** — when a customer pays several months at once. Suggestion: later amounts shrink and due dates stay.

---

## 5. Where to change things

| I want to change... | Change it here |
|---|---|
| The commission rate (fixed at 10%) | Rule 3 |
| The 0.5% yearly bonus | Section 4, once agreed |
| The months we offer (now 6 / 8 / 10 / 14) | Booking fields in Section 2, then [WORKFLOWS.md](WORKFLOWS.md) use case 5 |
| A monthly due date for one booking | [WORKFLOWS.md](WORKFLOWS.md) use case 5 |
| The landmark shown on sheets | Person fields in Section 2 |
| The items we sell | the items list |
| Who can do what | Section 1 |
