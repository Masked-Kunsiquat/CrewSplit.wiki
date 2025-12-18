# FX Implementation Summary

This page details the architecture for the multi-currency system in CrewSplit, designed to be **offline-first** and **deterministic**.

**Responsible Agents:** SYSTEM ARCHITECT & LOCAL DATA ENGINEER

## Goals
1.  **Offline Support:** Expenses can be entered and converted without an active internet connection.
2.  **Auditability:** Historical rates used for a trip are preserved (via snapshots).
3.  **Flexibility:** Support for API rates, manual overrides, and synced rates.

## Database Schema

### `fx_rates` (The Cache)
Stores exchange rates from various sources.
* **Primary Key:** UUID
* **Core Columns:** `base_currency`, `quote_currency`, `rate` (Float64), `source` (frankfurter, manual, etc.), `fetched_at`.
* **Priority System:**
    * `manual` (100): User overrides always win.
    * `frankfurter` (50): Primary API.
    * `exchangerate-api` (40): Fallback API.
* **Versioning:** Multiple rates for the same pair can exist; the system selects based on Priority + Recency.

### `fx_rate_snapshots` (The Audit Trail)
*Optional / Phase 3 Feature*
Links a specific closed trip to the exact rates used at the time of settlement, ensuring that re-opening a trip years later yields the exact same math.

## Data Flow

### 1. Rate Fetching
* **Trigger:** Background hook on app startup.
* **Logic:** Checks if rates are stale (> 7 days default). If online, fetches latest batch from Frankfurter API.

### 2. Conversion (Read)
When displaying an expense in `TripCurrency`:
1.  Look up `fx_rates` for the pair `ExpenseCurrency -> TripCurrency`.
2.  Filter by `is_archived = 0`.
3.  Sort by `priority DESC`, `fetched_at DESC`.
4.  If direct rate missing, check for inverse `TripCurrency -> ExpenseCurrency`.
5.  If both missing, prompt user for Manual Rate.

### 3. Manual Entry (Write)
* User enters a rate in Settings > Exchange Rates.
* Stored with `source: 'manual'` and `priority: 100`.
* Immediately supersedes any API rate for that pair.

## Key Design Decisions

### Bidirectional Storage
We explicitly store both `USD -> EUR` and `EUR -> USD`.
* **Why?** Avoids floating-point division errors (`1 / rate`) during high-volume queries. Storage is cheap; accuracy is paramount.

### Float Storage
Rates are stored as `REAL` (Float64).
* **Why?** APIs return floats. Determinism is enforced at the *application* level by rounding the final calculated cent amount, not the rate itself.

### Soft Deletes
Rates are never hard-deleted, only marked `is_archived = 1`.
* **Why?** Preserves data integrity for old trips that may still reference these rates via snapshots.