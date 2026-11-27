# DGS Accounting & Dashboard

> Plain-English solution design, renamed fields, diagrams and worked examples: [SOLUTION-DESIGN.md](SOLUTION-DESIGN.md)

1. customer
2. booking
3. collection
4. agent
5. supervisor
6. owner

## Account

 1. name
 2. address
 3. phone
 4. unique identity (maybe name + birth date + aadhaar last 4 digits)

## Customer

1. account id

## Booking

1. purchase items
2. total price
3. down payment
4. tenure
5. assigned agent id
6. customer id
7. date
8. payment due (recomputed after collection)

## Collection

1. booking id
2. due this month
3. payment received
4. collector agent id (default assigned agent id)
5. date

## Agent

 1. account id
 2. supervisor id

## Commission

1. month
2. agent id
3. amount (recomputed after collection)

SELECT payment_received FROM collections WHERE date.month = ? AND agent_id = ?
sum of payment_received * 10% = commission amount
[commission info is visible all the time and updated on collection]

## Supervisor

1. account id

## Collection Sheet

1. month
2. for agent id

need to generate monthly collection sheet for assigned agent
SELECT booking_id, total_price, down_payment, booking_date, tenure FROM bookings WHERE agent_id = ?
SELECT payment_received FROM collections WHERE booking_id = ?
total_price - down_payment - sum of all payment received = payment due
[should i recalculate payment_due on demand or create a calculated field that changes on new collection?]

payment_due / (tenure - current month - booking_date) = due this month
[should i generate and store future collections until tenure to show on dashboard or any easier way?]

### Owner creates customer, supervisor, bookings and views dashboard

### Supervisor creates agents, prints collection sheet and collects money from agents and records collections

### Agent follows collection sheet to collects money
