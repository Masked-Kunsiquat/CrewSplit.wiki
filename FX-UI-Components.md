# FX UI Components

This page serves as a reference for the UI components used in the multi-currency system. These components are designed to handle stale rates, missing data, and manual entry flows with zero friction.

**Responsible Agent:** UI/UX ENGINEER

## Component Hierarchy

### 1. Rate List Screen
**Route:** `/fx-rates/`
* **Purpose:** Displays all cached exchange rates.
* **Structure:**
    * **Header:** Staleness warning (if applicable), Summary Card.
    * **List:** FlatList of Rate Cards (Currency Pair, Rate, Source, Age).
    * **Footer:** "Add Manual Rate" button.

### 2. Manual Rate Entry
**Route:** `/fx-rates/manual`
* **Purpose:** Allows users to override API rates.
* **Key Features:**
    * Currency Pickers (From/To).
    * Real-time Preview ("1 USD = 0.92 EUR").
    * Validation checks (Rate > 0).

### 3. NoRateAvailableModal
**Type:** Overlay Component
* **Trigger:** Thrown when `FX_RATE_NOT_FOUND` error occurs during settlement.
* **Actions:**
    * "Fetch Online" (Try API again).
    * "Enter Manually" (Deep link to Manual Entry).
    * "Cancel".

## Color Coding & Visuals

### Rate Age Indicators
Rates are color-coded in the UI to indicate reliability:
* 🟢 **Fresh (< 24h):** `theme.colors.success` (#4ade80).
* ⚪ **Standard (1-7 days):** `theme.colors.textSecondary` (#a0a0a0).
* 🟡 **Stale (> 7 days):** `theme.colors.warning` (#fbbf24).

### Source Icons
* ✏️ **Manual:** Priority 100.
* 🏦 **Frankfurter:** Priority 50.
* 🌐 **ExchangeRate-API:** Priority 40.

## Integration Patterns

### Handling Missing Rates
Do not fail silently. Wrap settlement calculations in a try/catch block and trigger the modal if a rate is missing.

```tsx
try {
  const rate = provider.getRate(from, to);
} catch (error) {
  if (error.code === 'FX_RATE_NOT_FOUND') {
    setShowNoRateModal(true);
  }
}
```

## Displaying Warnings
Use the `StalenessWarningBanner` component when displaying settlements derived from data older than 7 days.
```tsx
<StalenessWarningBanner
  currencyPair="USD → EUR"
  daysOld={14}
  onRefresh={refreshRates}
/>
```