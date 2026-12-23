# DGS — Pictures and Examples

> [REQUIREMENTS.md](REQUIREMENTS.md) has the roles, fields and rules. [WORKFLOWS.md](WORKFLOWS.md) has the 14 use cases.
> This file has the **pictures, worked examples and printable sheets** only. If a rule changes, change the requirements first.

---

## 1. Who talks to whom

```mermaid
flowchart TB
    Owner["<b>Owner</b><br/>only account<br/>customers, series, agents,<br/>bookings, collections, sheets"]
    Series["<b>Series A–Z</b><br/>one agent each"]
    Agent["<b>Agent</b><br/><i>no system login</i>"]
    Customer["<b>Customer</b><br/>buys & pays"]
    Booking["<b>Booking</b><br/>e.g. A-22"]
    System[("<b>DGS System</b><br/>offline PC app")]

    Owner -->|"assigns"| Series
    Series -->|"has one"| Agent
    Owner -->|"adds booking under<br/>a chosen series/agent"| Booking
    Customer -->|"makes"| Booking
    Owner -->|"prints sheets"| Agent
    Agent -->|"visits & collects"| Customer
    Customer -.->|"UPI goes straight to Owner"| Owner
    Agent -->|"cash + signed sheet, with UPI ID"| Owner
    Owner -->|"records collection"| System
    System -->|"dashboard, outstanding,<br/>collections by agent"| Owner
```

```mermaid
flowchart LR
    A((Owner)) --- S((Series)) --- G((Agent)) --- C((Customer))
```

**Only the Owner signs in. Agent has no access to the system.** Everything comes back on paper.

---

## 2. How the records connect

```mermaid
erDiagram
    PERSON ||--o| CUSTOMER : "is entered as"
    PERSON ||--o| AGENT : "is entered as"
    AGENT ||--|| SERIES : "has one"
    CUSTOMER ||--o{ BOOKING : "makes"
    SERIES ||--o{ BOOKING : "numbers"
    BOOKING ||--o{ COLLECTION : "receives"
    AGENT ||--o{ COLLECTION : "collects"
```

**Read this as:** a person can be a customer or an agent. A customer can make many bookings, in the same or different series. Each series has one agent and one continuing set of booking numbers. Each booking has many collections. Each collection records the agent who collected it. There is no commission record.

---

## 3. The monthly rhythm

```mermaid
sequenceDiagram
    participant Own as Owner
    participant Sys as DGS System
    participant Ag as Agent (paper only)
    participant Cust as Customer

    Own->>Sys: Add customer, agent/series, booking
    Sys-->>Own: Customer tenure sheet (fixed installments)
    Own->>Sys: Print monthly sheet + booking-dates table
    Sys-->>Own: Printed sheets
    Own->>Ag: Hand over the sheets
    Ag->>Cust: Ask for the amount to collect
    alt Cash
        Cust-->>Ag: Cash
    else UPI
        Cust->>Own: UPI payment
        Cust-->>Ag: Transaction ID
    end
    Ag->>Ag: Update customer sheet by hand
    Ag->>Own: Money + signed sheet
    Own->>Sys: Record collection (amount, cash/UPI, ID, agent)
    Note over Sys: Still owed drops. Fixed installment stays.<br/>Any payment clears this month's marker.<br/>No commission.
    Sys-->>Own: Dashboard and collections by agent refresh
```

```mermaid
flowchart TD
    Start(["Agent visits customer"]) --> Paid{"Money received?"}
    Paid -->|"Full or part"| Rec["Owner records collection"]
    Paid -->|"None"| Skip["No collection record"]
    Rec --> Clear["Any payment clears this month's marker"]
    Skip --> Wait{"Due date passed?"}
    Wait -->|"Yes"| Mark["Show No payment this month"]
    Wait -->|"No"| Fine["Nothing marked yet"]
```

---

## 4. No-payment timeline

```mermaid
flowchart LR
    Due["Monthly due date"] --> Paid{"Any payment this month?"}
    Paid -->|"Yes, even part"| Fine["No marker"]
    Paid -->|"No"| Over["<b>No payment this month</b>"]
    Over --> Later{"Payment later this month?"}
    Later -->|"Yes"| Clear["Marker cleared"]
    Later -->|"No"| Stay["Marker stays for this month"]
```

There is no separate Defaulter marker.

A part payment clears the month’s marker but the unpaid part stays in still owed and is added to next month’s amount to collect. A customer shown in red because money is still owed is a separate signal.

---

## 5. UPI money path

```mermaid
flowchart LR
    Cust((Customer)) -->|"UPI payment"| Own((Owner's account))
    Cust -->|"tells the agent the transaction ID"| Ag["Agent<br/>writes it on the paper sheet"]
    Ag -->|"hands over signed sheet"| Own
    Own -->|"types ID into the system"| Sys[("DGS System")]
    Own -.->|"money already arrived here"| Sys
```

The system does not receive the UPI money. It only records the **transaction ID** so the Owner can match it.

---

## 6. Worked example — one booking

Booking **A-22**: final price **₹24,000**, down payment **₹4,000**, balance **₹20,000**, **10 months**, monthly due day **5th**, sale **28 Dec 2025**.

Fixed installment = ₹20,000 ÷ 10 = **₹2,000**. First due date is **5 Jan 2026**.

| Month | Due date | Installment | Unpaid from before | To collect this month | Money received | Still owed after | Marker |
|---|---|---:|---:|---:|---:|---:|---|
| 1 | 5 Jan | ₹2,000 | ₹0 | ₹2,000 | ₹2,000 | ₹18,000 | — |
| 2 | 5 Feb | ₹2,000 | ₹0 | ₹2,000 | ₹2,000 | ₹16,000 | — |
| 3 | 5 Mar | ₹2,000 | ₹0 | ₹2,000 | ₹1,000 *(short)* | ₹15,000 | — |
| 4 | 5 Apr | ₹2,000 | ₹1,000 | ₹3,000 | ₹3,000 | ₹12,000 | — |
| 5 | 5 May | ₹2,000 | ₹0 | ₹2,000 | ₹0 | ₹12,000 | **No payment this month** |
| 6 | 5 Jun | ₹2,000 | ₹2,000 | ₹4,000 | ₹4,000 | ₹8,000 | — |

The installment stays at ₹2,000. The unpaid amount is added to the next month’s collection. Amounts are rounded to the nearest rupee; in the last month, ask for whatever is left.

---

## 7. Collections under an agent — example

Agent **Ravi Kumar**, series **A**, March 2026.

| Date | Booking | Customer | Money received | Method | UPI ID |
|---|---|---|---:|---|---|
| 3 Mar | A-31 | Sunita Devi | ₹2,000 | Cash | — |
| 6 Mar | A-34 | Arjun Singh | ₹1,500 | UPI | UPI-884210 |
| 18 Mar | A-38 | Neha Kumari | ₹1,500 | Cash | — |
| **Total** | | | **₹5,000** | | |

A collection stays attached to its booking number and records the agent who collected it. If a new agent takes over series A, past collections stay under the old agent; later collections under the same booking numbers go under the new agent. There is no commission.

---

## 8. Dashboard picture

```text
┌──────────────────────────────────────────────────────────────────────┐
│  DGS Dashboard                             March 2026               │
├──────────────┬──────────────┬──────────────┬────────────────────────┤
│ Bookings     │ Received     │ Still owed   │ No payment this month  │
│ this month   │ this month   │ (all time)   │                        │
│    18        │   ₹48,500    │   ₹3,21,000  │    3                   │
└──────────────┴──────────────┴──────────────┴────────────────────────┘

 Monthly money received
 Jan  ████████████████████  ₹42,000
 Feb  █████████████████████ ₹45,000
 Mar  ██████████████████████ ₹48,500  ← current month
```

Customers with still owed are shown in red on customer screens. Red is not printed.

```mermaid
pie showData
    title March snapshot (example numbers)
    "Received this month" : 48500
    "Still owed overall" : 321000
```

---

## 9. Printable booking-dates table (agent signs it)

```text
Booking Dates Sheet — Agent Ravi Kumar — Series A — March 2026

 Booking   Customer        Booking date   Monthly due date   Still owed   Agent sign
 A-31      Sunita Devi     05-Jan-2026    5th                ₹8,000       _______________
 A-34      Arjun Singh     12-Jan-2026    5th                ₹8,000       _______________
 A-38      Neha Kumari     28-Jan-2026    10th               ₹9,500       _______________

Agent name: ____________________  Signature: ____________________  Date: __________
```

---

## 10. Printable customer tenure sheet (given at booking)

```text
Customer Tenure Sheet — Sunita Devi — Booking A-31
Series A    Agent Ravi Kumar

Items: [items]                 Final price: ₹14,000      Down payment: ₹2,000
Balance: ₹12,000               Months: 6                 Monthly installment: ₹2,000
Due day: 10th                  Booking date: 20-Jan-2026  First due date: 10-Feb-2026

 Month   Due date      Installment   Paid (by hand)   Balance (by hand)   Agent sign
 1       10-Feb-2026   ₹2,000        ____________     ____________        ____________
 2       10-Mar-2026   ₹2,000        ____________     ____________        ____________
 3       10-Apr-2026   ₹2,000        ____________     ____________        ____________
 4       10-May-2026   ₹2,000        ____________     ____________        ____________
 5       10-Jun-2026   ₹2,000        ____________     ____________        ____________
 6       10-Jul-2026   ₹2,000        ____________     ____________        ____________

Last month: whatever is left.
Printed at booking. Agent updates Paid and Balance by hand.
```

---

## 11. Planned vs. actual

Only **real money** gets a collection record. Future months are worked out when a sheet or the dashboard is opened.

| Month | Amount to collect — calculated, no record | Money received — real record |
|---|---|---:|
| Feb 2026 | ₹2,000 | ✅ ₹2,000 |
| Mar 2026 | ₹2,000 | ✅ ₹1,500 |
| Apr 2026 | ₹2,500 *(₹2,000 + ₹500 unpaid)* | ⏳ not yet — nothing stored |
| May 2026 | worked out later | ⏳ not yet — nothing stored |

```mermaid
flowchart LR
    subgraph STORED["✅ Stored in the system"]
        C1["Feb collection<br/>₹2,000"]
        C2["Mar collection<br/>₹1,500"]
    end
    subgraph CALC["⏳ Calculated on the fly"]
        P1["Apr amount to collect<br/>₹2,500"]
        P2["May amount to collect<br/>worked out later"]
    end
    C2 -->|"fixed installment + unpaid earlier"| P1
    P1 -->|"once paid, becomes a stored collection"| Real["✅ Real collection recorded<br/>balance and marker update"]
```

Show future months in a lighter colour labelled **Planned**, and past months in a darker colour labelled **Collected**.

---

## 12. Decisions and open questions

Decisions live in [docs/DECISIONS.md](docs/DECISIONS.md). Open questions are in [REQUIREMENTS.md](REQUIREMENTS.md), Section 4.
