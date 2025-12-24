# Settlement Math Verification

This page documents the verification analysis performed on the Settlement Module to ensure strict functional purity and correctness.

**Responsible Agent:** MODELER

## Definition of Purity
To guarantee the safety of financial calculations, all core functions in the Settlement Module must satisfy these criteria:
1.  **Deterministic:** Same inputs always produce same outputs.
2.  **No Side Effects:** No external state modification or I/O.
3.  **No Dependencies:** Relies *only* on input parameters (no database, no UI).
4.  **Referential Transparency:** A function call can be replaced by its result without changing the program behavior.

## Function Analysis

### 1. `normalizeShares`
* **Purpose:** Converts abstract splits (%, weight, etc.) into exact cent amounts.
* **Verification:**
    * ✅ **No Mutations:** Creates new arrays; inputs remain untouched.
    * ✅ **Deterministic Rounding:** Uses `Math.floor` and the "Largest Remainder Method" to ensure the sum equals the total exactly.
    * ✅ **Stable Sorting:** Tie-breaking is done via index/ID to prevent random distribution of remainder cents.

### 2. `calculateBalances`
* **Purpose:** Aggregates all expenses to determine who owes what.
* **Verification:**
    * ✅ **No Side Effects:** Pure data transformation (Array → Map → Array).
    * ✅ **Conservation:** Mathematical proof ensures `Sum(NetPositions) === 0`.
    * ✅ **No I/O:** Operates solely on memory structures.

### 3. `optimizeSettlements`
* **Purpose:** Resolves debts with minimal transactions.
* **Verification:**
    * ✅ **Deterministic Algorithm:** Uses a Greedy strategy with strictly sorted inputs (Amount Descending + ID Ascending).
    * ✅ **No Randomness:** Matching logic is rigid and reproducible.
    * ✅ **Traceability:** Every resulting settlement amount is derived directly from the net positions.

## Composition Verification
Since all three core functions are pure, their composition (`normalize` → `balance` → `optimize`) is also guaranteed to be pure.
* **Input:** `Expenses`, `Splits`, `Participants`
* **Output:** `SettlementPlan`
* **Guarantee:** Running this pipeline 1,000 times on the same data will yield 1,000 identical results.

## Traceability
Every number in the final output can be traced back to source data:
* Normalized amounts derive from `expense.amount` and `split.share`.
* Net positions derive from summing normalized amounts.
* Settlements derive from the greedy matching of net positions.
* **No "magic numbers" or hidden state are used.**

## See Also
- [[Settlement Module Overview]]
- [[Settlements Summary]]
