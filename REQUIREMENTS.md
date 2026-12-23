# DGS — Requirements

What the system must do, in plain words.

- Pictures and examples: [VISUALS.md](VISUALS.md)
- Step-by-step work: [WORKFLOWS.md](WORKFLOWS.md)

If a rule changes, change it here first, then update the other two.

---

## 1. Who does what

The app runs offline on one PC. It needs one account.

- **Owner** — the only account. Adds customers, series, agents and bookings. Assigns an agent to a series and may assign a new agent to an existing series. Chooses the series and agent for each booking. Works out the price after interest and types it in. Chooses the down payment, months, sale date and monthly due day. Records collections. Corrects or cancels collections. Discontinues bookings. Prints agent sheets and customer tenure sheets. Sees the dashboard, customers with outstanding in red and collections under agents. Receives UPI money.
- **Agent** — no system login. Has one series. Works from printed sheets, collects cash or asks the customer to pay the Owner by UPI, writes the UPI transaction ID on the sheet, signs it and hands it back. Updates the customer's printed tenure sheet by hand.
- **Customer** — buys items and pays every month. A customer is not tied to a series and can book in different series.

There is no Supervisor role or record.

The system gives every record a number so we can find it again. Booking numbers use the series letter, such as A-22.

---

## 2. What we keep

### Person

One entry per human. Written once, used for customers and agents.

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

A customer is separate from series. They can have bookings in different series.

### Series

- letter A–Z
- the one agent assigned

Each series has one agent, and each agent has one series.

### Agent

- the person
- their series

### Booking — one sale

- customer
- series — chosen by the Owner, with its agent
- items bought
- final price — the Owner adds interest, works out the amount and types it in. The system does **not** calculate interest.
- down payment paid on day one
- number of months: 6, 8, 10 or 14
- monthly installment — fixed at booking
- date of sale
- monthly due day — the day of the month, chosen by the Owner
- first due date — in the month after booking
- still owed
- no-payment-this-month marker — set after the due date passes with no payment that month
- active, closed or discontinued
- if discontinued: date and reason

### Collection — one payment received

- booking and its booking number
- date the money came in
- what we expected this month
- what we actually got
- how it was paid: Cash or UPI
- UPI transaction ID — written on the paper sheet by the agent, typed in by the Owner
- the agent who collected it

---

## 3. Rules

1. **Still owed** = final price − down payment − all money received so far. It never goes below zero.
2. **Fixed installment** — set at booking as (final price − down payment) ÷ months, rounded to the nearest rupee. It does not change. The first due date is the chosen due day in the month after booking. Each month the customer owes that installment plus anything left unpaid from earlier months. In the last month, ask for whatever is left.
3. **Part payments** are allowed. The unpaid part stays in still owed and is added to the next amount to collect.
4. **A larger payment** up to still owed is allowed as one collection. It only lowers still owed. The fixed installments stay the same, and the booking closes when nothing is owed.
5. **No-payment marker** — after the monthly due date passes, the booking is marked if nothing was paid that month. Any payment that month clears it, including a part payment. The marker is separate from still owed.
6. **Interest** is worked out by the Owner outside the system. Only the final price goes in.
7. **Overpayment is refused** — money received cannot be more than still owed. No credit is kept.
8. **Series and agents** — series are A–Z. Each series has one agent and each agent has one series. The Owner assigns an agent to a series and chooses the series and agent for each booking.
9. **Booking numbers** — automatic: the series letter plus the next number in that series, such as A-22. Numbers are never reused and continue after an agent changes.
10. **New agent for a series** — the Owner may assign a new agent to an existing series. The series keeps its letter, bookings, collection history and booking numbers. The new agent collects its active bookings from then on. Customer records do not move. Past collections stay with the agent who collected them.
11. **Customers across series** — a customer is not tied to a series and may have bookings in different series.
12. **Collections under agents** — every collection records the agent who collected it. It defaults to the current agent of the booking’s series; the Owner may choose another agent when entering an older paper sheet. The Owner can view collections under each agent. There is no commission.
13. **Customers with outstanding** — shown in red on screen when their total still owed is above zero. Discontinued balances do not count. Red is not used on printed sheets. This is separate from the no-payment marker.
14. **Data integrity** — the system refuses:
    - money received of zero or less
    - money received more than still owed
    - no payment method
    - UPI without a transaction ID, or a transaction ID already used
    - a date in the future, or before the booking date
    - still owed below zero
    - a final price of zero or less, or a down payment larger than the final price
    - months other than 6, 8, 10 or 14
    - a phone number that is not 10 digits, a PIN that is not 6, or an Aadhaar entry that is not 4
15. **Due day** — if the chosen day does not exist in a month, use that month’s last day.
16. **Duplicate person** — warn when name + date of birth + last 4 digits, or phone, matches someone already saved. Show how many bookings that person has and how much they still owe. The Owner decides whether to add.
17. **Corrections** — Owner only, with a reason. Cancel the wrong collection — it stays in the records, marked cancelled — then record a new one. Still owed, the no-payment marker, collections under agents and customer outstanding are recalculated.
18. **Closed booking** — when still owed reaches zero, it is marked closed. It leaves future sheets and refuses new collections.
19. **Discontinued booking** — Owner only, with a reason. The Owner may stop collecting after collecting what could be collected, or when the remaining amount is not worth pursuing. It leaves future sheets and refuses new collections. The unpaid remainder is written off and no longer counts as outstanding or in red. The record stays visible. A fully paid booking closes instead.
20. **Printed sheets** — the monthly collection sheet and booking-dates table are for agents. The customer tenure sheet is printed at booking and shows the full tenure dates and fixed installments. The agent updates payments and balance on the customer sheet by hand.

---

## 4. To confirm with client

Nothing at present.

---

## 5. Where to change things

| I want to change... | Change it here |
|---|---|
| Fixed installments and first due date | Rule 2 |
| The no-payment marker | Rule 5 |
| Overpayment handling | Rule 7 |
| Series, booking numbers and agent changes | Rules 8–10 |
| Collections under agents | Rule 12 |
| Red outstanding display | Rule 13 |
| The months we offer (now 6 / 8 / 10 / 14) | Booking fields in Section 2, then [WORKFLOWS.md](WORKFLOWS.md) use case 5 |
| A monthly due date for one booking | [WORKFLOWS.md](WORKFLOWS.md) use case 5 |
| The landmark shown on sheets | Person fields in Section 2 |
| The items we sell | the items list |
| Who can do what | Section 1 |
