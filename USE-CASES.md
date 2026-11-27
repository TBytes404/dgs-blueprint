# DGS — Use Cases

Simple notes for everyone. No tech words.
Pictures and printable sheets are in [VISUALS.md](VISUALS.md). If a rule changes, change it here first.

---

## 1. Who does what

- **Owner** — adds customers, supervisors and bookings; adds an agent under any supervisor; works out the price after interest and types it in; picks the monthly due date; is the **only** person who fixes or edits a collection; sees the dashboard; receives UPI money.
- **Supervisor** — adds **their own** agents; prints the monthly collection sheet and the booking-dates table; takes cash from collectors; records collections, including UPI transaction IDs reported by the collector.
- **Collector (agent)** — **no system login** in this local MVP. Works from the printed sheet, collects cash or asks the customer to pay the Owner by UPI, writes the UPI transaction ID on the sheet, signs it and hands it back.
- **Customer** — buys items and pays every month.

The system gives every record a number so we can find it again.

---

## 2. What we keep

### Person

One entry per human. We write it once and use it for customers, agents and supervisors.

- name
- address
- **landmark** — the shop, corner or nearby house that helps someone find them
- phone
- date of birth
- last 4 digits of Aadhaar
- a check that warns us if the same person is added twice (made from name + date of birth + last 4 digits)

### Customer

- the person
- active or closed
- **defaulter marker** — set after 3 months with no payment

### Booking — one sale

- customer
- the agent who will collect
- items bought
- **final price** — the Owner adds interest, works out the amount and types it in. The system does **not** calculate interest.
- down payment paid on day one
- number of months: **6, 8, 10 or 14**
- date of sale
- **monthly due date** — the day of the month, chosen by the Owner when the booking is made
- still owed
- **overdue marker** — set when a due date passes and that month is not fully paid

### Collection — one payment received

- booking
- date the money came in
- what we expected to get this month
- what we actually got
- how it was paid: **Cash** or **UPI**
- **UPI transaction ID** — the collector writes it on the paper sheet, the Supervisor types it in
- the agent who collected it

### Agent

- the person
- their supervisor

### Supervisor

- the person

### Commission

- month
- agent
- amount earned at **10%**
- rate used that month
- yearly **0.5% bonus** — mentioned but **to confirm** (see Section 6)

---

## 3. Rules

1. **Still owed** = final price − down payment − all money received so far.
2. **Due this month** = still owed ÷ months left. Round to the nearest rupee. In the last month, ask for whatever is left.
3. **Commission** = 10% of the money an agent collected that month. The 0.5% yearly bonus is not agreed yet, so leave it out until confirmed.
4. **Overdue** — if the monthly due date passes and that month is not fully paid, mark the booking overdue. A short payment still counts as overdue.
5. **Defaulter** — if 3 months pass with **no payment at all**, mark the customer a defaulter.
6. **Clearing markers** — markers are cleared **only when all missed months are paid**. A part payment that does not cover the missed months leaves the markers on.
7. **Part payments** are allowed. The unpaid part stays in "still owed" and spreads into later months.
8. **Interest** is handled by the Owner outside the system. Only the final price goes in.
9. **Advance payments** — a customer may pay more than one month at once. The money is recorded; how it changes future due dates is **to confirm** (see Section 6).

---

## 4. Use cases

Each one says: **Who / When / Do / System / Seen on**.

### 1. Add a person

- **Who:** Owner
- **When:** someone new joins or buys
- **Do:** write name, address, landmark, phone, date of birth and last 4 Aadhaar digits
- **System:** makes the duplicate check and gives the person a number
- **Seen on:** list of people, printed sheets

### 2. Add a customer

- **Who:** Owner
- **When:** someone buys on monthly payments
- **Do:** find the person, mark them active
- **System:** links that person as a customer
- **Seen on:** customer list, booking form

### 3. Add a supervisor

- **Who:** Owner
- **When:** we need someone to look after agents
- **Do:** find the person, add them as a supervisor
- **System:** links that person as a supervisor
- **Seen on:** supervisor list

### 4. Add an agent

- **Who:** Supervisor (adds their own agent) or Owner (adds under any supervisor)
- **When:** we need someone to collect money
- **Do:** find the person, choose the supervisor they work under
- **System:** puts the agent under that supervisor
- **Seen on:** agent list, collection sheet

### 5. Create a booking

- **Who:** Owner
- **When:** a customer buys items
- **Do:** pick the customer, pick the agent, write the items, type the **final price after interest**, write the down payment, choose **6 / 8 / 10 / 14** months, write the sale date and choose the **monthly due date**
- **System:** sets still owed = final price − down payment; sets the first due date; puts the booking on the agent's sheet
- **Seen on:** dashboard, printed sheet, booking-dates table

### 6. Make the monthly collection sheet

- **Who:** Supervisor
- **When:** at the start of every month
- **Do:** choose the month and the agent, then print
- **System:** finds that agent's bookings; works out each amount due; flags overdue bookings; adds up the totals
- **Seen on:** printed sheet only — agents have no login

### 7. Collector collects money

- **Who:** Collector (no system access)
- **When:** visiting a customer
- **Do:** show the amount due; take cash, or ask the customer to pay the Owner by UPI; if UPI, write the **transaction ID** on the paper sheet; sign the sheet; hand the money and sheet to the Supervisor
- **System:** nothing changes yet — the record is made when the Supervisor logs it
- **Seen on:** paper collection sheet

### 8. Supervisor records a collection

- **Who:** Supervisor
- **When:** the collector hands over money and the signed sheet
- **Do:** pick the booking, enter the date, the amount received, **Cash or UPI**, and the transaction ID if UPI
- **System:** lowers still owed; adds to that agent's 10% commission; checks overdue and defaulter markers and clears them only if all missed months are paid
- **Seen on:** booking, dashboard, commission

### 9. Check an agent's commission

- **Who:** Owner, Supervisor or Agent
- **When:** any time
- **Do:** choose the month and the agent
- **System:** adds up that agent's money received in that month, takes 10%, shows the rate used
- **Seen on:** commission screen

### 10. Open the dashboard

- **Who:** Owner
- **When:** any time
- **Do:** open the dashboard
- **System:** counts bookings this month, money received this month, still owed overall, commission this month, overdue bookings and defaulters; shows the monthly bars
- **Seen on:** dashboard

### 11. Fix or edit a collection

- **Who:** **Owner only**
- **When:** an amount, date or UPI ID was typed wrong
- **Do:** open that collection, change it, or delete it
- **System:** rebuilds still owed, that month's commission and the markers
- **Seen on:** booking, commission, dashboard

### 12. Close a booking

- **Who:** Owner or Supervisor
- **When:** still owed reaches zero
- **Do:** mark the booking closed (or let the system do it)
- **System:** leaves it off next month's sheet
- **Seen on:** customer's record, next month's sheet

### 13. Print booking dates for collector signature

- **Who:** Owner or Supervisor
- **When:** before a collector starts their round, or for records
- **Do:** choose the agent and month, then print the table of customers and their booking dates
- **System:** lists each booking with its date, monthly due date and still owed, with a signature line
- **Seen on:** printed table signed by the collector — example in [VISUALS.md](VISUALS.md)

### 14. Record a payment covering several months

- **Who:** Supervisor
- **When:** a customer pays more than one month at once
- **Do:** record the full amount received in one collection
- **System:** lowers still owed. How future due dates move is **to confirm** — see Section 6.
- **Seen on:** booking, collection sheet

---

## 5. Small changes people ask for

| I want to change... | Change it here |
|---|---|
| The commission rate (now 10%) | Rule 3 in Section 3 |
| The 0.5% yearly bonus | Section 6 once confirmed |
| The months we offer (now 6 / 8 / 10 / 14) | Booking fields in Section 2, then the booking form |
| A monthly due date for one booking | Use case 5 |
| The landmark shown on sheets | Person fields in Section 2 |
| The items we sell | the items list |
| Who can do what | Section 1 |

---

## 6. To confirm later

- **Yearly bonus:** the 0.5% was mentioned, but we still need to agree **0.5% of what** and **when it is paid**. Until then, commission stays at 10%.
- **Advance payments:** when a customer pays several months at once, do the future due dates move forward, or do the due dates stay and only the amounts shrink?
