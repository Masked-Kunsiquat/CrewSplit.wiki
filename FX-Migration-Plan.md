# FX Migration Plan

This page documents the database migration strategy for introducing multi-currency support.

**Responsible Agent:** SYSTEM ARCHITECT

## Objectives
1.  Create `fx_rates` table for offline caching.
2.  Create `fx_rate_snapshots` table for audit trails.
3.  Ensure 100% backward compatibility for existing single-currency trips.

## Schema Changes

### New Table: `fx_rates`
* **Columns:** `id` (UUID), `base_currency`, `quote_currency`, `rate`, `source`, `fetched_at`, `priority`, `is_archived`.
* **Indexes:**
    * `currency_pair_idx`: Fast lookups during conversion.
    * `fetched_at_idx`: Efficient staleness checks.

### New Table: `fx_rate_snapshots`
* **Columns:** `id`, `trip_id` (FK), `fx_rate_id` (FK), `snapshot_type` (trip_close, export).
* **Constraints:** `ON DELETE RESTRICT` for rates (prevents deleting a rate that is part of a snapshot).

## Migration Strategy

### Phase 1: Generation
* Run `npx drizzle-kit generate` to create SQL.
* Verify indexes and foreign key constraints.

### Phase 2: Application
* Migrations run automatically on app startup via `useDbMigrations()`.
* **Safety:** The migration is additive. No existing tables (Trips, Expenses) are modified, ensuring zero risk of data loss.

### Phase 3: Post-Migration Implementation
1.  **Repository Layer:** Implement `FxRateRepository`.
2.  **Provider Layer:** Implement `CachedFxRateProvider`.
3.  **Sync Layer:** Add background fetch hooks.
4.  **UI Layer:** Add manual entry screens.

## Backward Compatibility
* **Existing Trips:** Continue to work as-is. `fx_rate_snapshots` will be empty for them until they are closed or exported.
* **Fallback:** If the `fx_rates` table is empty, the app falls back to the "Manual Entry" flow, which behaves similarly to the legacy behavior but with structured storage.

## Rollback Plan
Since the migration is additive:
1.  **Code Revert:** Revert the application code to use the `StubFxRateProvider`.
2.  **Database:** The new tables can remain in the database unused without impacting the application.