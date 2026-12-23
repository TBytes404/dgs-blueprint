# DGS — Workflows

The 14 things people do. Roles, fields and rules: [REQUIREMENTS.md](REQUIREMENTS.md).
Pictures: [VISUALS.md](VISUALS.md).

Each one says **Who / When / Do / System / Seen on**.

---

### 1. Add a person

- **Who:** Owner
- **When:** someone new joins or buys
- **Do:** write name, address, landmark, PIN, phone, date of birth and last 4 Aadhaar digits
- **System:** makes the duplicate check and gives the person a number
- **Seen on:** list of people, printed sheets

### 2. Add a customer

- **Who:** Owner
- **When:** someone buys on monthly payments
- **Do:** find the person, mark them active
- **System:** links that person as a customer, separate from any series
- **Seen on:** customer list, booking form

### 3. Add an agent to a series

- **Who:** Owner
- **When:** a new agent joins
- **Do:** find the person, add them as an agent and assign one unused series letter A–Z
- **System:** links the agent to that one series
- **Seen on:** series and agent list, printed sheets

### 4. Assign a new agent to a series

- **Who:** Owner
- **When:** an agent is replaced
- **Do:** choose the existing series and the new agent
- **System:** keeps the series letter, bookings, collection history and booking numbers; the new agent handles active bookings; past collections stay with the agent who collected them
- **Seen on:** series and agent list, the new agent’s next sheets, collection history

### 5. Create a booking and print the customer tenure sheet

- **Who:** Owner
- **When:** a customer buys items
- **Do:** choose the customer, choose the series and agent, write the items, type the **final price after interest**, write the down payment, choose **6 / 8 / 10 / 14** months, write the sale date and choose the **monthly due date**
- **System:** gives the next booking number in the series, such as A-22; sets still owed = final price − down payment; works out the **fixed monthly installment**; sets the first due date in the month after booking; puts the booking on that agent’s series; prints the customer tenure sheet with the full schedule
- **Seen on:** dashboard, booking list, printed customer tenure sheet

### 6. Print the monthly collection sheet

- **Who:** Owner
- **When:** at the start of every month
- **Do:** choose the month and the agent, then print
- **System:** finds that agent’s active bookings; works out the fixed installment plus anything unpaid from earlier months; shows still owed and the no-payment marker; adds up the totals; prints **money received this month**
- **Seen on:** printed sheet only — agents have no login

### 7. Print the booking-dates table

- **Who:** Owner
- **When:** before an agent starts a round, or for records
- **Do:** choose the agent and month, then print
- **System:** lists each booking with its number, booking date, monthly due date, still owed and a signature line
- **Seen on:** printed table signed by the agent — example in [VISUALS.md](VISUALS.md)

### 8. Agent collects money

- **Who:** Agent (no system access)
- **When:** visiting a customer
- **Do:** show the amount to collect; take cash, or ask the customer to pay the Owner by UPI; if UPI, write the **transaction ID** on the paper sheet; update the customer’s tenure sheet by hand; sign the sheet; hand the money and sheet to the Owner
- **System:** nothing changes yet — the Owner records it
- **Seen on:** paper collection sheet and customer tenure sheet

### 9. Owner records a collection

- **Who:** Owner
- **When:** the agent hands over the money and signed sheet
- **Do:** pick the booking, enter the date, the amount received, **Cash or UPI**, the transaction ID if UPI, and the agent who collected it (already filled as the series’s current agent)
- **System:** refuses an amount more than still owed; lowers still owed; records the collection under the booking number and collecting agent; clears the no-payment marker if this month has a payment; adds the money to that agent’s collections; no commission
- **Seen on:** booking, dashboard, collections under agents, customer outstanding

### 10. View collections under agents

- **Who:** Owner
- **When:** any time
- **Do:** choose an agent and a month, or view all
- **System:** lists the collections with date, booking number, customer, amount, Cash or UPI and transaction ID; adds up the total received
- **Seen on:** collections screen

### 11. Open the dashboard

- **Who:** Owner
- **When:** any time
- **Do:** open the dashboard
- **System:** counts bookings this month, money received this month, still owed overall and bookings marked no payment this month; shows the monthly bars
- **Seen on:** dashboard

### 12. Correct or cancel a collection

- **Who:** **Owner only**
- **When:** an amount, date, UPI ID or collecting agent was typed wrong
- **Do:** open that collection, give a reason, and cancel it; then record the correct one
- **System:** keeps the cancelled entry, recalculates still owed, the no-payment marker, collections under agents and customer outstanding
- **Seen on:** booking, collections, dashboard, cancelled records

### 13. Discontinue a booking

- **Who:** Owner
- **When:** collection is no longer worth pursuing, or after collecting what could be collected
- **Do:** give a reason and mark the booking discontinued
- **System:** stops all collection, writes off the unpaid remainder, removes it from future sheets and stops counting it as outstanding; the record stays visible. A fully paid booking closes instead.
- **Seen on:** booking, customer history, excluded from outstanding

### 14. Close a booking

- **Who:** Owner or the system
- **When:** still owed reaches zero
- **Do:** mark the booking closed (or let the system do it)
- **System:** leaves it off future sheets and refuses new collections
- **Seen on:** customer’s record, next month’s sheet
