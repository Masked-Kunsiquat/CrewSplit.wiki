# Settlement Module Overview

The Settlement Module is the "pure math engine" of CrewSplit. It is responsible for calculating debts and minimizing the number of transactions required to settle a trip.

**Responsible Agent:** MODELER (Math + Algorithm Engine)

## Core Philosophy

This module operates under strict "Purity Rules" to ensure financial accuracy and reproducibility.

1.  **Pure Functions:** No side effects, no database access, no UI dependencies.
2.  **Integer Math:** All currency amounts are handled in cents (integers) to avoid floating-point errors.
3.  **Determinism:** The same input data _always_ produces the exact same settlement output.
4.  **Conservation:** Net positions must always sum to zero (Total Paid = Total Owed).

## Core Algorithms

### 1. Share Normalization

**Function:** `normalizeShares(splits, expenseAmount)`
Converts various user-defined split types into specific cent amounts.

- **Input:** Split definitions (Equal, Percentage, Shares, Exact Amount).
- **Logic:** Uses `Math.floor` for base amounts and the "Largest Remainder Method" to distribute leftover cents.
- **Guarantees:** The sum of output amounts exactly equals the expense total.

### 2. Balance Calculation

**Function:** `calculateBalances(expenses, splits, participants)`
Determines the net position (Creditor vs. Debtor) for every participant across all expenses.

- **Formula:** `Net Position = Total Paid - Total Owed`
- **Result:**
  - **Positive (+):** Participant is owed money.
  - **Negative (-):** Participant owes money.
  - **Zero (0):** Participant is settled.

### 3. Transaction Minimization

**Function:** `optimizeSettlements(balances)`
Reduces the web of debts into the fewest possible payments using a **Greedy Algorithm**.

- **Process:**
  1.  Separate participants into **Debtors** (owe money) and **Creditors** (owed money).
  2.  Sort both lists by absolute amount descending.
  3.  Match the largest Debtor with the largest Creditor.
  4.  Create a transaction for the minimum of the two amounts.
  5.  Update balances and repeat until all debts are settled.
- **Efficiency:** Guarantees at most `N-1` transactions for `N` participants.
- **No Circular Debts:** Ensures A pays B, rather than A pays B pays C pays A.

## Architecture Layers

The module is structured in three strict layers to prevent "pollution" of the math logic:

| Layer            | Responsibility                                                      | dependencies                |
| :--------------- | :------------------------------------------------------------------ | :-------------------------- |
| **1. Pure Math** | The algorithms described above.                                     | None (No DB, No UI).        |
| **2. Service**   | Fetches data from DB, converts to `TripCurrency`, calls Math layer. | Database, Math Layer.       |
| **3. Hooks**     | React hooks (`useSettlement`) for UI consumption.                   | Service Layer, React state. |

## Purity Verification

All functions have been verified to satisfy the following:

- ✅ **No Mutations:** Inputs are never modified.
- ✅ **No External State:** No global variables or system clocks.
- ✅ **Traceability:** Every output number can be mathematically traced to a specific input.

## See Also

- [[Settlements Summary]]
- [[Settlements Index]]
