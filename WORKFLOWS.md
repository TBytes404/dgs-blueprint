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
- **System:** finds that agent's bookings; works out each amount due; flags overdue bookings; adds up the totals; prints **money received this month**
- **Seen on:** printed sheet only — agents have no login

### 7. Agent collects money

- **Who:** Agent (no system access)
- **When:** visiting a customer
- **Do:** show the amount due; take cash, or ask the customer to pay the Owner by UPI; if UPI, write the **transaction ID** on the paper sheet; sign the sheet; hand the money and sheet to the Supervisor
- **System:** nothing changes yet — the record is made when the Supervisor logs it
- **Seen on:** paper collection sheet

### 8. Supervisor records a collection

- **Who:** Supervisor
- **When:** the agent hands over money and the signed sheet
- **Do:** pick the booking, enter the date, the amount received, **Cash or UPI**, and the transaction ID if UPI
- **System:** lowers still owed; adds to that agent's 10% commission; checks overdue and defaulter markers and clears them only if all missed months are paid
- **Seen on:** booking, dashboard, commission

### 9. Check an agent's commission

- **Who:** Owner, Supervisor
- **When:** any time
- **Do:** choose the month and the agent
- **System:** adds up that agent's money received in that month, takes 10%
- **Seen on:** commission screen; agents see the money received on their printed monthly sheet and work out 10%

### 10. Open the dashboard

- **Who:** Owner
- **When:** any time
- **Do:** open the dashboard
- **System:** counts bookings this month, money received this month, still owed overall, commission this month, overdue bookings and defaulters; shows the monthly bars
- **Seen on:** dashboard

### 11. Correct or cancel a collection

- **Who:** **Owner only**
- **When:** an amount, date or UPI ID was typed wrong
- **Do:** open that collection, give a reason, and cancel it; then record the correct one
- **System:** keeps the cancelled entry, recalculates still owed, that month's commission and the markers
- **Seen on:** booking, commission, dashboard, cancelled records

### 12. Close a booking

- **Who:** Owner or Supervisor
- **When:** still owed reaches zero
- **Do:** mark the booking closed (or let the system do it)
- **System:** leaves it off next month's sheet and refuses new collections
- **Seen on:** customer's record, next month's sheet

### 13. Print booking dates for agent signature

- **Who:** Owner or Supervisor
- **When:** before an agent starts their round, or for records
- **Do:** choose the agent and month, then print the table of customers and their booking dates
- **System:** lists each booking with its date, monthly due date and still owed, with a signature line
- **Seen on:** printed table signed by the agent — example in [VISUALS.md](VISUALS.md)

### 14. Record a payment covering several months

- **Who:** Supervisor
- **When:** a customer pays more than one month at once
- **Do:** record the full amount received in one collection
- **System:** lowers still owed. How later amounts change is still to confirm — see [REQUIREMENTS.md](REQUIREMENTS.md), Section 4
- **Seen on:** booking, collection sheet
