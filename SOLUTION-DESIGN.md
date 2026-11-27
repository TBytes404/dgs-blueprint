# DGS Accounting & Dashboard — Software Solution Blueprint

> **Who this is for:** Everyone on the team — owners, supervisors, agents, and support.
> **You do not need to know how to code** to read this or to suggest a change. Every rule is written in plain words with an example, and there is a section at the end that shows *where to change things*.
>
> Related: [README.md](README.md) (the original rough notes)

---

## 1. The business in one page

We sell items on **easy monthly payments**. A customer chooses items, pays some money upfront (the **down payment**), and pays the rest over an agreed number of months.

The software has five jobs:

1. Remember every **customer** and every **booking** (sale).
2. Tell each **agent** who to visit this month and **how much to ask for**.
3. **Record money** when it is collected.
4. Always show **how much is still owed** on each booking.
5. Work out **agent commission** automatically and give the owner a **dashboard**.

```mermaid
flowchart TB
    Owner["<b>Owner</b><br/>Sets up customers,<br/>supervisors & bookings<br/>Watches the dashboard"]
    Supervisor["<b>Supervisor</b><br/>Creates agents<br/>Prints monthly sheets<br/>Takes money & records it"]
    Agent["<b>Agent</b><br/>Follows the sheet<br/>Collects from customers"]
    Customer["<b>Customer</b><br/>Buys items<br/>Pays monthly"]

    Owner -->|"creates"| Supervisor
    Owner -->|"creates"| Customer
    Owner -->|"creates"| AgentBooking["<b>Booking</b><br/>the sale and its<br/>payment plan"]
    Supervisor -->|"creates"| Agent
    Supervisor -->|"gives monthly collection sheet"| Agent
    Agent -->|"visits and collects"| Customer
    Agent -->|"hands money over"| Supervisor
    Supervisor -->|"records collection"| System[("<b>DGS System</b>")]
    Customer -->|"is linked to"| AgentBooking
    System -->|"dashboard & commission"| Owner
    System -->|"up-to-date sheet"| Supervisor
```

**The chain of command, simply:**

```mermaid
flowchart LR
    A((Owner)) --- B((Supervisor)) --- C((Agent)) --- D((Customer))
```

---

## 2. Who can do what

| Task | Owner | Supervisor | Agent | Customer |
|---|:---:|:---:|:---:|:---:|
| Add / edit a customer | ✅ | ➖ | ➖ | ➖ |
| Add / edit a supervisor | ✅ | ➖ | ➖ | ➖ |
| Create a booking (sale) | ✅ | ➖ | ➖ | ➖ |
| Create an agent | ✅ | ✅ | ➖ | ➖ |
| Print the monthly collection sheet | ✅ | ✅ | ➖ | ➖ |
| Collect money from a customer | ➖ | ➖ | ✅ | ➖ |
| Hand money to supervisor and **record** it | ➖ | ✅ | ➖ | ➖ |
| See commission | ✅ | ✅ (their team) | ✅ (their own) | ➖ |
| See the dashboard | ✅ | ✅ (their area) | ➖ | ➖ |

> ✅ = allowed  ·  ➖ = not allowed
> **Why it matters:** only the supervisor records collections. That way the money and the record always come from the same person, and commission cannot be argued over.

---

## 3. The names we will use

### 3.1 Naming rules (so everyone reads the same thing)

- Use **full words**, not short codes (`Assigned Agent ID`, not `ag_id`).
- **`ID`** means an automatic number the system gives to a record — nobody types it.
- **`Amount`** always means money. **`Date`** always means a calendar date.
- A name says **what the field holds**, e.g. `Amount Collected`, not `payment_received`.
- Anything the **system calculates** is marked 🤖. Anything a **person types** is marked ✍️.

### 3.2 Quick translation table (old notes → new names)

| Old note | New name | Where it lives |
|---|---|---|
| Account | **Person** | Shared details |
| name | **Full Name** | Person |
| address | **Address** | Person |
| phone | **Mobile Number** | Person |
| unique identity | **Identity Key** | Person |
| account id | **Person ID** | Person |
| purchase items | **Items Purchased** | Booking |
| total price | **Total Sale Amount** | Booking |
| down payment | **Down Payment Received** | Booking |
| tenure | **Repayment Period (Months)** | Booking |
| assigned agent id | **Assigned Agent ID** | Booking |
| customer id | **Customer ID** | Booking |
| date (booking) | **Booking Date** | Booking |
| payment due | **Outstanding Balance** | Booking |
| due this month | **Amount Due This Month** | Collection / Sheet |
| payment received | **Amount Collected** | Collection |
| collector agent id | **Collecting Agent ID** | Collection |
| date (collection) | **Collection Date** | Collection |
| supervisor id | **Reporting Supervisor ID** | Agent |
| amount (commission) | **Commission Amount** | Commission |
| month (commission) | **Commission Month** | Commission |
| for agent id | **Agent ID** | Monthly Collection Sheet |

---

### 3.3 Person — one place for everyone's details

Everyone (customer, agent, supervisor, owner) is a person. We keep their details **once** and link their role to it. No more typing the same address twice.

| Field | Filled by | Plain-English meaning | Example |
|---|---|---|---|
| **Person ID** | 🤖 System | The system's private number for this person | `P-00814` |
| **Full Name** | ✍️ Owner | Name as on ID proof | `Ravi Kumar` |
| **Date of Birth** | ✍️ Owner | Used to tell two people with the same name apart | `12-08-1990` |
| **Aadhaar Last 4 Digits** | ✍️ Owner | Only the last four digits — we never store the full number | `4821` |
| **Address** | ✍️ Owner | Where the person lives | `12, Main Road, ...` |
| **Mobile Number** | ✍️ Owner | Contact number | `98XXXXXX21` |
| **Identity Key** | 🤖 System | Auto-made from Full Name + Date of Birth + last 4 digits. Warns us if someone is entered twice. | `Ravi Kumar / 12-08-1990 / 4821` |

### 3.4 Customer

| Field | Filled by | Plain-English meaning |
|---|---|---|
| **Customer ID** | 🤖 System | The customer's number |
| **Person ID** | 🤖 System | Points to the person's name, address and phone |
| **Customer Status** | ✍️ Owner | `Active` or `Closed` — closed customers drop off the monthly sheet *(helpful extra)* |

### 3.5 Booking — the sale and its payment plan

| Field | Filled by | Plain-English meaning | Example |
|---|---|---|---|
| **Booking ID** | 🤖 System | The sale's number | `B-1042` |
| **Booking Date** | ✍️ Owner | Day the sale was made | `05-Jan-2026` |
| **Customer ID** | ✍️ Owner | Who bought it | `C-00310` |
| **Assigned Agent ID** | ✍️ Owner | The agent who will collect | `A-0007` |
| **Items Purchased** | ✍️ Owner | What was bought | `2 fans, 1 mixer` |
| **Total Sale Amount** | ✍️ Owner | Full price of the items | `₹24,000` |
| **Down Payment Received** | ✍️ Owner | Money paid on day one | `₹4,000` |
| **Repayment Period (Months)** | ✍️ Owner | How many months to pay the rest | `10` |
| **Outstanding Balance** | 🤖 System | **Still owed** = Total Sale Amount − Down Payment − all collections so far | `₹18,000` |

### 3.6 Collection — one payment event

> There is **one Collection record each time money is actually received**. One booking will have many collections.

| Field | Filled by | Plain-English meaning | Example |
|---|---|---|---|
| **Collection ID** | 🤖 System | The payment's own number | `COL-90211` |
| **Booking ID** | ✍️ Supervisor | Which sale this payment is for | `B-1042` |
| **Collection Date** | ✍️ Supervisor | Day money was received | `05-Feb-2026` |
| **Amount Due This Month** | 🤖 System | What we expected to collect (saved as a snapshot) | `₹2,000` |
| **Amount Collected** | ✍️ Supervisor | What was **actually** received (can be part-payment) | `₹1,500` |
| **Collecting Agent ID** | 🤖 System | Who collected; starts as the Assigned Agent ID | `A-0007` |
| **Payment Method** | ✍️ Supervisor | `Cash` / `UPI` / `Bank` *(helpful extra)* | `Cash` |

### 3.7 Agent, Supervisor and Owner

| Record | Field | Filled by | Meaning |
|---|---|---|---|
| **Agent** | Agent ID | 🤖 | Agent's number |
| | Person ID | 🤖 | Their name and phone |
| | Reporting Supervisor ID | ✍️ Owner/Supervisor | Their boss |
| **Supervisor** | Supervisor ID | 🤖 | Supervisor's number |
| | Person ID | 🤖 | Their name and phone |
| **Owner** | Owner ID | 🤖 | Owner's number (owner is a role, no boss) |

### 3.8 Commission

| Field | Filled by | Plain-English meaning |
|---|---|---|
| **Commission Month** | 🤖 System | Which month this is for |
| **Agent ID** | 🤖 System | Who earned it |
| **Commission Amount** | 🤖 System | 10% of all money that agent collected in that month |
| **Commission Rate Used (%)** | 🤖 System | Stores the rate at the time, so old months do not change if the rate is changed later |

### 3.9 Monthly Collection Sheet

| Field | Filled by | Plain-English meaning |
|---|---|---|
| **Sheet Month** | ✍️ Supervisor | Which month's work |
| **Agent ID** | ✍️ Supervisor | Who is using the sheet |
| **Generated On** | 🤖 System | When the sheet was printed |
| **Sheet lines** | 🤖 System | Customer name, Booking ID, Amount Due This Month, Outstanding Balance, last collection date |

---

## 4. How the pieces connect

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

    PERSON {
        string Person_ID PK
        string Full_Name
        date Date_of_Birth
        string Aadhaar_Last_4
        string Address
        string Mobile_Number
        string Identity_Key
    }
    CUSTOMER {
        string Customer_ID PK
        string Person_ID FK
        string Customer_Status
    }
    BOOKING {
        string Booking_ID PK
        string Customer_ID FK
        string Assigned_Agent_ID FK
        date Booking_Date
        string Items_Purchased
        number Total_Sale_Amount
        number Down_Payment_Received
        number Repayment_Period_Months
        number Outstanding_Balance
    }
    COLLECTION {
        string Collection_ID PK
        string Booking_ID FK
        string Collecting_Agent_ID FK
        date Collection_Date
        number Amount_Due_This_Month
        number Amount_Collected
    }
    AGENT {
        string Agent_ID PK
        string Person_ID FK
        string Reporting_Supervisor_ID FK
    }
    SUPERVISOR {
        string Supervisor_ID PK
        string Person_ID FK
    }
    COMMISSION {
        string Commission_Month PK
        string Agent_ID FK
        number Commission_Amount
        number Commission_Rate_Used
    }
```

**Read this as:** a Person can be a customer, agent or supervisor. A customer can have many bookings. Each booking has one assigned agent and many collections. Each collection is done by one agent. Agents report to one supervisor and earn one commission row per month.

---

## 5. The three business rules (written for humans)

### Rule 1 — Outstanding Balance (how much is still owed)

> **Outstanding Balance = Total Sale Amount − Down Payment Received − all Amounts Collected so far**

- This is shown on every booking and on the owner's dashboard.
- It goes **down every time a collection is recorded**.
- It can never go below zero — the system should stop and ask if someone enters more than is owed.

**Example:** `₹24,000 − ₹4,000 down − ₹2,000 collected = ₹18,000 still owed.`

---

### Rule 2 — Amount Due This Month

> **Amount Due This Month = Outstanding Balance ÷ number of monthly payments still left**

- "Payments still left" = Repayment Period (Months) − months already passed since the Booking Date.
- Round to the nearest rupee.
- **In the final month, ask for the full remaining balance**, whatever it is. This clears any few-rupees difference caused by rounding.
- If a customer pays only part, the rest stays in the balance and is shared across the remaining months next time.

**Worked example — Booking `B-1042`** (Total `₹24,000`, Down payment `₹4,000`, 10 months)

| Month | Amount Due This Month | Amount Collected | Outstanding Balance after | Months left |
|---|---:|---:|---:|---:|
| 1 | ₹2,000 | ₹2,000 | ₹18,000 | 9 |
| 2 | ₹2,000 | ₹2,000 | ₹16,000 | 8 |
| 3 | ₹2,000 | ₹1,000 *(short)* | ₹15,000 | 7 |
| 4 | ₹2,143 *(15,000 ÷ 7)* | ₹2,143 | ₹12,857 | 6 |
| 5 | ₹2,143 | ₹2,143 | ₹10,714 | 5 |

Notice how the short payment in month 3 quietly spreads into later months. Nobody has to renegotiate the plan.

---

### Rule 3 — Commission Earned

> **Commission Amount = 10% × total Amount Collected by that agent in that month**

- Commission is **always visible** and updates as soon as a collection is recorded.
- Old months keep the rate that was used at the time (so changing the rate today does not rewrite last month).

**Example — Agent `A-0007`, March 2026**

| Collection | Amount Collected |
|---|---:|
| B-1042 | ₹2,000 |
| B-1055 | ₹1,500 |
| B-1091 | ₹1,500 |
| **Total collected** | **₹5,000** |
| **Commission (10%)** | **₹500** |

---

## 6. The monthly rhythm (how work actually flows)

```mermaid
sequenceDiagram
    participant Own as Owner
    participant Sup as Supervisor
    participant Sys as DGS System
    participant Ag as Agent
    participant Cust as Customer

    Own->>Sys: Add customer, supervisor and booking
    Note over Sys: Outstanding Balance = Total Sale − Down Payment
    Sup->>Sys: Generate collection sheet for this month
    Sys-->>Sup: Bookings with Amount Due This Month
    Sup->>Ag: Hand over the sheet
    Ag->>Cust: Ask for this month's amount
    Cust-->>Ag: Pays full / part
    Ag->>Sup: Hands over the money
    Sup->>Sys: Record Amount Collected
    Note over Sys: Outstanding Balance drops.<br/>Commission updates instantly.
    Sys-->>Own: Dashboard refreshed
    Sys-->>Sup: Next month's amounts recalculated
```

```mermaid
flowchart TD
    Start(["Agent visits customer"]) --> Q{"Did the customer pay?"}
    Q -->|"Full amount"| Full["Record full Amount Collected"]
    Q -->|"Part amount"| Part["Record part Amount Collected"]
    Q -->|"Nothing / not home"| Skip["No collection record<br/>balance stays the same"]
    Full --> Update["Outstanding Balance drops<br/>Commission increases"]
    Part --> Update
    Update --> Next["Next month's Amount Due<br/>is recalculated from the new balance"]
    Skip --> Next
```

---

## 7. The two open questions — answered

### ❓ Question 1: Should Outstanding Balance be recalculated every time, or saved and updated?

**Recommendation: Save it on the booking, and update it whenever a collection changes.**

Think of it like a **bank passbook**: the passbook shows the balance you can read at a glance, but the list of transactions is the proof. If a transaction is wrong, you fix the transaction and the balance is corrected.

| Option | Good | Not so good |
|---|---|---|
| Recalculate on demand | Always fresh | Every screen and printout has to do the maths; slower dashboards; harder to check old records |
| **Save it and update on collection (recommended)** | Fast dashboard, simple sheet, easy to explain | Needs one safety check (below) |

**Safety rule:** the list of **Collections is the real record**. The saved balance is a copy for quick reading. Add a **"Recheck balances"** button that rebuilds all balances from the collection list; use it if data was ever imported or edited by hand.

---

### ❓ Question 2: Should we create all future monthly collections up to the end of tenure?

**Recommendation: No. Only create a Collection when money is actually received.**

Create a collection record for **real money only**. Future months are **calculated when you need them** (sheet or dashboard) from the booking and the collections so far.

Why:

- No pile of empty "planned" rows to delete or fix when someone pays early, pays late, or pays extra.
- Late/part payments automatically change future amounts — no placeholder to update.
- Reports stay clean: every row in Collections means money really moved.

**Planned vs. actual — the visual:**

| Month | Amount Due This Month *(calculated, no record stored)* | Amount Collected *(real record stored)* |
|---|---:|---|
| Jan 2026 | ₹2,000 | ✅ `COL-90201` · ₹2,000 |
| Feb 2026 | ₹2,000 | ✅ `COL-90211` · ₹1,500 |
| Mar 2026 | ₹2,143 | ⏳ not yet — nothing stored |
| Apr 2026 | will be worked out later | ⏳ not yet — nothing stored |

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

> **Dashboard tip:** show future months in a lighter colour labelled **"Planned"** and past months in a darker colour labelled **"Collected"**. That makes it obvious what is real and what is an estimate.

---

## 8. What the screens could look like

### Owner dashboard

```text
┌──────────────────────────────────────────────────────────────┐
│  DGS Dashboard                        March 2026            │
├──────────────┬──────────────┬──────────────┬─────────────────┤
│ Bookings     │ Collected    │ Still owed   │ Commission      │
│ this month   │ this month   │ (all time)   │ this month      │
│    18        │   ₹48,500    │   ₹3,21,000  │   ₹4,850        │
└──────────────┴──────────────┴──────────────┴─────────────────┘

 Monthly collections
 Jan  ████████████████████  ₹42,000
 Feb  █████████████████████ ₹45,000
 Mar  ██████████████████████ ₹48,500  ← current month

 ┌─────────────────────────────┬─────────────────────────────┐
 │ Collections by agent        │ Bookings ending this month  │
 │ A-0007  ₹12,000  (₹1,200)   │ B-1042 · Ravi Kumar         │
 │ A-0012  ₹9,500   (₹950)     │ B-1091 · Sunita Devi        │
 └─────────────────────────────┴─────────────────────────────┘
```

```mermaid
pie showData
    title March snapshot (example numbers)
    "Collected this month" : 48500
    "Still owed overall" : 321000
```

### Supervisor's monthly collection sheet

```text
Collection Sheet — March 2026 — Agent A-0007 (Ravi Kumar)

 Booking   Customer        Due this month   Still owed    Last paid
 B-1042    Ravi Kumar      ₹2,143           ₹12,857       05-Feb-26
 B-1055    Sunita Devi     ₹1,000           ₹8,000        12-Feb-26
 B-1091    Arjun Singh     ₹2,500           ₹17,500       28-Feb-26
 ─────────────────────────────────────────────────────────────────
 TOTAL                     ₹5,643           ₹38,357

 [Print]   [Record collection]   [Recheck balances]
```

The agent gets the same list, simplified for a phone: **customer name, amount to ask for, and a button to mark paid.**

---

## 9. Changing things without touching code

| I want to change... | Where to change it | What happens |
|---|---|---|
| Commission rate (now 10%) | The **Commission rule** (Rule 3) / a Settings page | New months use the new rate; old months keep the old rate |
| The items we sell | The **Items list** on the booking form | Everyone sees the new list when creating a booking |
| Rounding rule | Rule 2 | Future "Amount Due This Month" values follow the new rule |
| Who can record collections | The **roles table** (Section 2) | Permissions change, no development needed |
| A field name or label | Section 3 field tables | Update it here first so the team and the screen agree |
| A new status (e.g. `Paused`) | Customer Status field | Add the option to the dropdown |
| Mobile sheet layout | Section 8 agent view | Agree the layout here before building it |

> **Golden rule:** if a rule is written in this document as a sentence, it should be changeable as a setting — not buried in code.

---

## 10. Small glossary

| Term | Meaning in plain words |
|---|---|
| **Booking** | One sale, with its items, price and payment plan |
| **Down payment** | Money paid on the day of the sale |
| **Repayment period / tenure** | Number of months agreed to pay the rest |
| **Outstanding balance** | How much the customer still owes right now |
| **Collection** | One actual payment received (a real event, saved) |
| **Amount Due This Month** | What we expect to ask for this month (calculated) |
| **Collection sheet** | The agent's to-do list for the month |
| **Commission** | The agent's share: 10% of what they collected |
| **Identity Key** | Auto combination of name + date of birth + Aadhaar last 4, to catch duplicate entries |
| **Source of truth** | The record we trust when something disagrees — here, the **list of Collections** |

---

## 11. Getting started — checklist

1. [ ] Agree the **names in Section 3** and use them everywhere (sheets, forms, conversations).
2. [ ] Confirm the two decisions in **Section 7** (save balance ✅, no pre-created future collections ✅).
3. [ ] Confirm the **commission rate (10%)** and the **rounding rule** in Section 5.
4. [ ] Enter all people once in **Person**, then attach their role.
5. [ ] Enter existing bookings with Total Sale Amount and Down Payment; let the system fill the balance.
6. [ ] Enter historical collections so balances and commission are correct from day one.
7. [ ] Run **Recheck balances** and compare with the owner's numbers.
8. [ ] Print one month's sheet for one agent and walk through it together before going live.
9. [ ] Keep this document next to the system — update it whenever a rule changes.

---

*Questions or a rule that does not match reality? Change the sentence in this document first, then make the software match it.*
