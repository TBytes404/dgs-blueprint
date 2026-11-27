# DGS — Pictures and Examples

> [USE-CASES.md](USE-CASES.md) has the **words**: roles, fields, rules and 14 use cases.
> This file has the **pictures, worked examples and printable sheets** only. If a rule changes, change the use-cases file first.

---

## 1. Who talks to whom

```mermaid
flowchart TB
    Owner["<b>Owner</b><br/>setup, prices, due dates,<br/>fixes collections, dashboard"]
    Supervisor["<b>Supervisor</b><br/>own agents, printed sheets,<br/>records money"]
    Collector["<b>Collector / Agent</b><br/><i>no system login</i>"]
    Customer["<b>Customer</b><br/>buys & pays"]
    Booking["<b>Booking</b><br/>sale + payment plan"]
    System[("<b>DGS System</b>")]

    Owner -->|"creates"| Supervisor
    Owner -->|"creates"| Customer
    Owner -->|"creates"| Booking
    Owner -->|"can add agent under any supervisor"| Collector
    Supervisor -->|"adds own agent"| Collector
    Supervisor -->|"prints monthly sheet & booking dates"| Collector
    Collector -->|"visits & collects"| Customer
    Customer -.->|"UPI goes straight to Owner"| Owner
    Collector -->|"cash + signed sheet, with UPI ID"| Supervisor
    Supervisor -->|"records collection"| System
    Customer -->|"is linked to"| Booking
    System -->|"dashboard & commission"| Owner
    System -->|"up-to-date sheets"| Supervisor
```

```mermaid
flowchart LR
    A((Owner)) --- B((Supervisor)) --- C((Collector)) --- D((Customer))
```

**Collector has no access to the system.** Everything comes back on paper.

---

## 2. How the records connect

```mermaid
erDiagram
    PERSON ||--o| CUSTOMER : "is entered as"
    PERSON ||--o| AGENT : "is entered as"
    PERSON ||--o| SUPERVISOR : "is entered as"
    CUSTOMER ||--o{ BOOKING : "makes"
    AGENT ||--o{ BOOKING : "is assigned to"
    BOOKING ||--o{ COLLECTION : "receives"
    AGENT ||--o{ COLLECTION : "collects"
    AGENT ||--o{ COMMISSION : "earns"
    SUPERVISOR ||--o{ AGENT : "manages"
```

**Read this as:** a person can be a customer, an agent or a supervisor. A customer can have many bookings. Each booking has one agent and many collections. Agents earn commission once per month.

---

## 3. The monthly rhythm

```mermaid
sequenceDiagram
    participant Own as Owner
    participant Sup as Supervisor
    participant Sys as DGS System
    participant Col as Collector (paper only)
    participant Cust as Customer

    Own->>Sys: Add customer, supervisor, booking<br/>(final price after interest, due date)
    Sup->>Sys: Print monthly sheet + booking-dates table
    Sys-->>Sup: Printed sheets
    Sup->>Col: Hand over the sheets
    Col->>Cust: Ask for this month's amount
    alt Cash
        Cust-->>Col: Cash
    else UPI
        Cust->>Own: UPI payment
        Cust-->>Col: Transaction ID (written on sheet)
    end
    Col->>Sup: Money + signed sheet
    Sup->>Sys: Record collection (amount, cash/UPI, transaction ID)
    Note over Sys: Still owed drops. Commission updates.<br/>Markers clear only if all missed months are paid.
    Sys-->>Own: Dashboard refreshed
```

```mermaid
flowchart TD
    Start(["Collector visits customer"]) --> Q{"Did the customer pay?"}
    Q -->|"Full amount"| Full["Record full amount received"]
    Q -->|"Part amount"| Part["Record part amount received"]
    Q -->|"Nothing / not home"| Skip["No collection record"]
    Full --> Mark["Check overdue & defaulter markers"]
    Part --> Mark
    Skip --> Mark
    Mark --> Clear{"Were all missed months paid?"}
    Clear -->|"Yes"| Done["Clear markers"]
    Clear -->|"No"| Stay["Markers stay on"]
    Done --> Next["Next month's due recalculated"]
    Stay --> Next
```

---

## 4. Overdue and defaulter timeline

```mermaid
flowchart LR
    Due["Monthly due date"] --> Paid{"Fully paid by then?"}
    Paid -->|"Yes"| Fine["No marker"]
    Paid -->|"No / short"| Over["<b>Overdue</b> marker"]
    Over --> Three{"3 months with no payment?"}
    Three -->|"Yes"| Def["<b>Defaulter</b> marker"]
    Three -->|"No"| Stay["Overdue marker stays"]
    Def --> All["All missed months paid"]
    All --> Clear["Both markers cleared"]
```

A part payment lowers the balance but **does not** clear a marker until every missed month is covered.

---

## 5. UPI money path

```mermaid
flowchart LR
    Cust((Customer)) -->|"UPI payment"| Own((Owner's account))
    Cust -->|"tells collector the transaction ID"| Col["Collector<br/>writes it on the paper sheet"]
    Col -->|"hands over signed sheet"| Sup["Supervisor"]
    Sup -->|"types ID into the system"| Sys[("DGS System")]
    Own -.->|"money already arrived here"| Sys
```

The system does not receive the UPI money. It only records the **transaction ID** so the Owner can match it.

---

## 6. Worked example — one booking

Booking: final price **₹24,000**, down payment **₹4,000**, **10 months**, monthly due date **5th**.

| Month | Due date | Due this month | Money received | Still owed after | Marker |
|---|---|---:|---:|---:|---|
| 1 | 5 Jan | ₹2,000 | ₹2,000 | ₹18,000 | — |
| 2 | 5 Feb | ₹2,000 | ₹2,000 | ₹16,000 | — |
| 3 | 5 Mar | ₹2,000 | ₹1,000 *(short)* | ₹15,000 | **Overdue** |
| 4 | 5 Apr | ₹2,143 | ₹3,143 *(this month + the ₹1,000 missed)* | ₹11,857 | cleared — all missed months paid |
| 5 | 5 May | ₹1,976 | — | — | — |

Amounts are rounded to the nearest rupee. In the last month we collect whatever is left.

---

## 7. Commission example

Agent `A-0007`, March 2026.

| Collection | Money received |
|---|---:|
| Booking 1 | ₹2,000 |
| Booking 2 | ₹1,500 |
| Booking 3 | ₹1,500 |
| **Total** | **₹5,000** |
| **Commission at 10%** | **₹500** |

The **0.5% yearly bonus** is still to confirm, so it is not shown here.

---

## 8. Dashboard picture

```text
┌──────────────────────────────────────────────────────────────────────┐
│  DGS Dashboard                             March 2026               │
├──────────────┬──────────────┬──────────────┬────────────────────────┤
│ Bookings     │ Received     │ Still owed   │ Commission this month  │
│ this month   │ this month   │ (all time)   │                        │
│    18        │   ₹48,500    │   ₹3,21,000  │   ₹4,850               │
├──────────────┴──────────────┼──────────────┴────────────────────────┤
│ Overdue bookings: 3         │ Defaulters: 1                         │
└─────────────────────────────┴───────────────────────────────────────┘

 Monthly money received
 Jan  ████████████████████  ₹42,000
 Feb  █████████████████████ ₹45,000
 Mar  ██████████████████████ ₹48,500  ← current month
```

```mermaid
pie showData
    title March snapshot (example numbers)
    "Received this month" : 48500
    "Still owed overall" : 321000
```

---

## 9. Printable booking-dates table (collector signs it)

```text
Booking Dates Sheet — Agent A-0007 — March 2026

 Booking   Customer        Booking date   Monthly due date   Still owed   Collector sign
 B-1042    Ravi Kumar      05-Jan-2026    5th                ₹18,000      _______________
 B-1055    Sunita Devi     12-Jan-2026    5th                ₹8,000       _______________
 B-1091    Arjun Singh     28-Jan-2026    10th               ₹17,500      _______________

 Collector name: ____________________  Signature: ____________________  Date: __________
```

---

## 10. Planned vs. actual

Only **real money** gets a collection record. Future months are worked out when a sheet or the dashboard is opened.

| Month | Due this month — calculated, no record | Money received — real record |
|---|---:|---|
| Jan 2026 | ₹2,000 | ✅ ₹2,000 |
| Feb 2026 | ₹2,000 | ✅ ₹1,500 |
| Mar 2026 | ₹2,143 | ⏳ not yet — nothing stored |
| Apr 2026 | worked out later | ⏳ not yet — nothing stored |

```mermaid
flowchart LR
    subgraph STORED["✅ Stored in the system"]
        C1["Jan collection<br/>₹2,000"]
        C2["Feb collection<br/>₹1,500"]
    end
    subgraph CALC["⏳ Calculated on the fly"]
        P1["Mar due<br/>₹2,143"]
        P2["Apr due<br/>to be decided"]
    end
    C2 -->|"new balance ÷ months left"| P1
    P1 -->|"once paid, becomes a stored collection"| Real["✅ Real collection recorded<br/>balance & commission update"]
```

Show future months in a lighter colour labelled **Planned**, and past months in a darker colour labelled **Collected**.

---

## 11. Decisions and open questions

**Save "still owed" on the booking, or work it out every time?**
Save it, and update it when a collection changes. Think of a bank passbook: the balance is quick to read, but the list of transactions is the proof. Add a **"Recheck balances"** button that rebuilds balances from the collection list if data was ever edited by hand.

**Create all future collections up to the end of the loan?**
No. Create a collection only when money actually arrives. Future months are calculated on the fly, so part payments change them automatically. Reports stay clean: every collection row means real money moved.

**Still to confirm** (written in [USE-CASES.md](USE-CASES.md), Section 6):

- how the **0.5% yearly bonus** is calculated and paid
- whether **advance payments** move future due dates or only reduce the amounts
