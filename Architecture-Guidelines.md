# Architecture Guidelines

**CrewSplit** uses a **local-first, three-layer architecture** with strict module colocation and dependency rules enforced by automated tooling.

---

## Table of Contents

- [Core Principles](#core-principles)
- [Layer Responsibilities](#layer-responsibilities)
- [Decision Tree: Where Does This Code Go?](#decision-tree-where-does-this-code-go)
- [Module Structure (Gold Standard)](#module-structure-gold-standard)
- [Dependency Flow Rules](#dependency-flow-rules)
- [Examples: Good vs Bad Patterns](#examples-good-vs-bad-patterns)
- [Testing Strategy](#testing-strategy)
- [Common Pitfalls](#common-pitfalls)
- [Migration Guide](#migration-guide)
- [Automated Enforcement](#automated-enforcement)

---

## Core Principles

### 1. Local-First Architecture

- **Offline by default**: App works fully without network
- **SQLite + Drizzle ORM**: All data persists locally
- **Deterministic calculations**: Same inputs → same outputs, always
- **No cloud dependency**: Sync is optional future enhancement

### 2. Module Colocation

All related code lives together under `src/modules/<domain>/`:

```
src/modules/expenses/
├── engine/          # Pure math/business logic
├── service/         # Orchestration layer
├── repository/      # Database access
├── hooks/           # React integration
├── screens/         # UI components
├── types.ts         # Domain types
└── __tests__/       # Tests colocated with code
```

**Never** scatter a module's code across top-level directories.

### 3. Three-Layer Separation

The architecture enforces strict separation between:

1. **Engine**: Pure, testable business logic (zero dependencies)
2. **Service**: Orchestration (calls engine + repository)
3. **Repository**: Database access only (no business logic)

See [settlements module](https://github.com/blainehansen/CrewSplit/tree/main/src/modules/settlement) for the gold standard implementation.

---

## Layer Responsibilities

| Layer | Purpose | Can Import From | **Cannot** Import From | Example |
|-------|---------|------------------|----------------------|---------|
| **Engine** | Pure math/logic | Types only | Repository, Hooks, React, Database, Services, Utils | `calculate-balances.ts` |
| **Service** | Orchestration | Engine, Repository interfaces, Types | Hooks, React, UI, Database directly | `SettlementService.ts` |
| **Repository** | Database access | Database, Types, Mappers | Engine, Service, Hooks, React | `expense-repository-impl.ts` |
| **Hooks** | React integration | Service, Repository (queries only), Types | Repository mutations (use Service) | `use-settlement.ts` |
| **Screens** | UI components | Hooks, Components, Types | Repository, Service, Database | `SettlementScreen.tsx` |
| **Utils** | Shared utilities | Types only | Modules (no circular deps) | `currency.ts` |

### Key Rules

- **Engine functions** are pure: no side effects, no external dependencies, 100% deterministic
- **Services** coordinate but don't contain business logic
- **Repositories** perform CRUD only (no calculations)
- **Hooks** bridge React to business logic
- **Screens** never import repositories or services directly

---

## Decision Tree: Where Does This Code Go?

```
START
  │
  ├─ Does it calculate/transform data?
  │   └─ YES → ENGINE LAYER
  │       ├─ Pure function (no DB, no React, no side effects)
  │       ├─ Example: normalizeShares(), calculateBalances()
  │       └─ Location: src/modules/<domain>/engine/
  │
  ├─ Does it coordinate multiple operations?
  │   └─ YES → SERVICE LAYER
  │       ├─ Loads data from repositories
  │       ├─ Calls engine functions
  │       ├─ Returns composed results
  │       ├─ Uses dependency injection for repositories
  │       └─ Location: src/modules/<domain>/service/
  │
  ├─ Does it read/write to the database?
  │   └─ YES → REPOSITORY LAYER
  │       ├─ CRUD operations only
  │       ├─ Uses Drizzle ORM
  │       ├─ Wraps multi-step operations in transactions
  │       └─ Location: src/modules/<domain>/repository/
  │
  ├─ Does it use React hooks (useState, useEffect, etc.)?
  │   └─ YES → HOOK LAYER
  │       ├─ Calls services (not repositories directly for mutations)
  │       ├─ Manages loading/error states
  │       ├─ Returns data + mutations to UI
  │       └─ Location: src/modules/<domain>/hooks/
  │
  ├─ Is it a UI component?
  │   └─ YES → SCREEN/COMPONENT LAYER
  │       ├─ Uses hooks only (never repositories/services directly)
  │       ├─ Handles user interaction
  │       ├─ Renders UI using theme tokens
  │       └─ Location: src/modules/<domain>/screens/ or src/ui/components/
  │
  └─ Is it a shared utility (formatting, validation, etc.)?
      └─ YES → UTILS LAYER
          ├─ No module-specific logic
          ├─ Reusable across modules
          ├─ Cannot import from modules (avoid circular deps)
          └─ Location: src/utils/
```

---

## Module Structure (Gold Standard)

The **settlements module** exemplifies the ideal structure:

```
src/modules/settlement/
├── engine/
│   ├── normalize-shares.ts       # Pure: Convert split types to amounts
│   ├── calculate-balances.ts     # Pure: Compute who owes whom
│   └── optimize-settlements.ts   # Pure: Minimize transactions
├── service/
│   ├── SettlementService.ts      # Orchestration: Load data + call engine
│   └── DisplayCurrencyAdapter.ts # Visual conversions (no data mutation)
├── hooks/
│   ├── use-settlement.ts         # Basic settlement data
│   └── use-settlement-with-display.ts # With display currency
├── screens/
│   └── SettlementScreen.tsx      # UI that uses hooks
├── types.ts                       # Domain types
└── __tests__/
    ├── normalize-shares.test.ts
    ├── calculate-balances.test.ts
    ├── optimize-settlements.test.ts
    └── integration.test.ts
```

### Why This Works

1. **Engine is 100% testable** without database or React
2. **Service coordinates** but contains no business logic
3. **Hooks provide React integration** without tight coupling
4. **Screens are thin** UI layers with zero business logic
5. **Tests are colocated** with the code they verify

---

## Dependency Flow Rules

### Allowed Dependency Flow

```
Engine ← Service ← Hooks ← Screens
   ↑        ↑
   │        │
   └────────┴─ Repository
```

- **Screens** → Hooks
- **Hooks** → Services
- **Services** → Engine + Repository interfaces
- **Repositories** → Database + Types
- **Engine** → Types only (zero dependencies)

### Forbidden Dependencies

❌ **Engine cannot import:**
- Repository, Service, Hooks, React, Database, Utils

❌ **Repository cannot import:**
- Engine, Service (except type-only imports from `service/types.ts`), Hooks, React

❌ **Service cannot import:**
- Hooks, React, UI, Database directly (use repository interfaces)

❌ **Hooks cannot import:**
- Repository mutations (use Service instead)

❌ **Screens cannot import:**
- Repository, Service, Database

❌ **Utils cannot import:**
- Modules (creates circular dependencies)

### Circular Dependency Prevention

Break cycles using these patterns:

1. **Dependency Inversion**: Define interfaces in `service/types.ts`, implement in repositories
2. **Direct Type Imports**: Import from `@modules/expenses/types` instead of barrel exports
3. **Service Coordination**: Services orchestrate cross-module operations

**Example:**

```typescript
// ❌ BAD: Repository imports Service (circular dependency)
import { ExpenseService } from '../service/ExpenseService';

// ✅ GOOD: Repository implements interface defined by Service
import type { IExpenseRepository } from '../service/types';
```

---

## Examples: Good vs Bad Patterns

### Example 1: Pure Engine Function

#### ✅ GOOD: Zero Dependencies

```typescript
// src/modules/settlement/engine/calculate-balances.ts

/**
 * Calculate net balances from expenses (pure function)
 * @param expenses - All expenses for the trip
 * @returns Net balance per participant (positive = owed, negative = owes)
 */
export function calculateBalances(
  expenses: Array<{ paidBy: string; splits: Array<{ participantId: string; amount: number }> }>
): Map<string, number> {
  const balances = new Map<string, number>();

  for (const expense of expenses) {
    // Payer gets positive balance (others owe them)
    const totalPaid = expense.splits.reduce((sum, split) => sum + split.amount, 0);
    balances.set(expense.paidBy, (balances.get(expense.paidBy) || 0) + totalPaid);

    // Each participant gets negative balance (they owe)
    for (const split of expense.splits) {
      balances.set(split.participantId, (balances.get(split.participantId) || 0) - split.amount);
    }
  }

  return balances;
}
```

**Why this is good:**
- No imports (except types)
- 100% deterministic
- Testable without database or React
- Single responsibility

#### ❌ BAD: Business Logic in Repository

```typescript
// ❌ DON'T DO THIS
export const getSettlementData = async (tripId: string) => {
  const expenses = await db.select().from(expensesTable).where(eq(expensesTable.tripId, tripId));

  // ❌ Business logic in repository!
  const balances = new Map<string, number>();
  for (const expense of expenses) {
    // calculation logic...
  }

  return balances;
};
```

**Why this is bad:**
- Mixes database access with business logic
- Impossible to test calculation without database
- Violates single responsibility principle

---

### Example 2: Service Orchestration

#### ✅ GOOD: Service Coordinates

```typescript
// src/modules/settlement/service/SettlementService.ts

import { calculateBalances } from '../engine/calculate-balances';
import type { IExpenseRepository } from './types';

export async function getSettlementData(
  tripId: string,
  deps: { expenseRepository: IExpenseRepository }
) {
  // 1. Load data from repository
  const expenses = await deps.expenseRepository.getByTripId(tripId);

  // 2. Call pure engine function
  const balances = calculateBalances(expenses);

  // 3. Return composed result
  return { balances, expenses };
}
```

**Why this is good:**
- Service only orchestrates (no business logic)
- Uses dependency injection (testable)
- Engine function is pure and reusable

#### ❌ BAD: Service Contains Business Logic

```typescript
// ❌ DON'T DO THIS
export async function getSettlementData(tripId: string) {
  const expenses = await db.select()...;

  // ❌ Business logic in service!
  const balances = new Map<string, number>();
  for (const expense of expenses) {
    balances.set(expense.paidBy, ...);
  }

  return balances;
}
```

**Why this is bad:**
- Business logic should be in engine layer
- Directly accesses database instead of using repository
- Not testable in isolation

---

### Example 3: Screen Using Hooks

#### ✅ GOOD: Screen Uses Hook

```typescript
// src/modules/settlement/screens/SettlementScreen.tsx

import { useSettlement } from '../hooks/use-settlement';

export function SettlementScreen({ tripId }: { tripId: string }) {
  const { data, loading, error } = useSettlement(tripId);

  if (loading) return <Text>Loading...</Text>;
  if (error) return <Text>Error: {error.message}</Text>;

  return (
    <View>
      {data.settlements.map(s => (
        <Text key={s.id}>{s.from} owes {s.to} {s.amount}</Text>
      ))}
    </View>
  );
}
```

**Why this is good:**
- Screen is thin UI layer
- All logic in hook
- Easy to test

#### ❌ BAD: Screen Calls Repository Directly

```typescript
// ❌ DON'T DO THIS
import { getExpenses } from '@modules/expenses/repository';
import { calculateBalances } from '@modules/settlement/engine/calculate-balances';

export function SettlementScreen({ tripId }: { tripId: string }) {
  const [data, setData] = useState(null);

  useEffect(() => {
    // ❌ Screen calling repository directly!
    getExpenses(tripId).then(expenses => {
      // ❌ Screen performing business logic!
      const balances = calculateBalances(expenses);
      setData(balances);
    });
  }, [tripId]);

  // ...
}
```

**Why this is bad:**
- Tight coupling between UI and data layer
- Business logic in UI component
- Violates layer boundaries

---

### Example 4: Currency Conversion

#### ✅ GOOD: Centralized Utility

```typescript
// src/utils/currency.ts

export const CurrencyUtils = {
  convertWithFxRate(amountMinor: number, fxRate: number): number {
    return Math.round(amountMinor * fxRate);
  }
};

// Usage in service
import { CurrencyUtils } from '@utils/currency';

const converted = CurrencyUtils.convertWithFxRate(1000, 0.92);
```

**Why this is good:**
- Single source of truth
- Deterministic rounding
- Reusable across modules

#### ❌ BAD: Inline FX Conversion

```typescript
// ❌ DON'T DO THIS
const convertedAmount = Math.round(originalAmount * fxRate);
```

**Why this is bad:**
- Duplicated logic across codebase
- Inconsistent rounding (could use `Math.floor` elsewhere)
- Hard to change conversion strategy globally
- **Blocked by ESLint rule**: `no-inline-fx-conversion`

---

### Example 5: Error Handling

#### ✅ GOOD: Centralized Error Factory

```typescript
// Using createAppError utility
import { createAppError } from '@utils/errors';

throw createAppError(
  'TRIP_NOT_FOUND',
  'Trip not found',
  { details: { tripId } }
);
```

**Why this is good:**
- Consistent error codes
- Structured error metadata
- Easy to filter in error logs

#### ❌ BAD: Manual Error Creation

```typescript
// ❌ DON'T DO THIS (outside engine layer)
throw new Error('Trip not found');
```

**Why this is bad:**
- No error code
- No structured metadata
- Inconsistent formatting
- **Blocked by ESLint rule**: `no-manual-error-creation`

**Exception**: Engine layer functions can throw plain `Error` objects to remain framework-agnostic.

---

## Testing Strategy

### Test Organization

Tests are **colocated** with the code they verify:

```
src/modules/settlement/__tests__/
├── normalize-shares.test.ts         # Unit: Engine function
├── calculate-balances.test.ts       # Unit: Engine function
├── optimize-settlements.test.ts     # Unit: Engine function
├── integration.test.ts              # Integration: End-to-end
└── display-currency-adapter.test.ts # Unit: Service function
```

### Testing Principles

1. **Engine functions**: Pure unit tests (no mocks needed)
2. **Services**: Test with mock repositories (dependency injection)
3. **Repositories**: Integration tests with real database
4. **Hooks**: Test with React Testing Library
5. **Screens**: Test user interactions and rendering

### Key Test Patterns

#### Testing Pure Engine Functions

```typescript
// __tests__/calculate-balances.test.ts
import { calculateBalances } from '../engine/calculate-balances';

describe('calculateBalances', () => {
  it('should calculate correct net balances', () => {
    const expenses = [
      { paidBy: 'alice', splits: [{ participantId: 'alice', amount: 500 }, { participantId: 'bob', amount: 500 }] }
    ];

    const balances = calculateBalances(expenses);

    expect(balances.get('alice')).toBe(500);  // Alice paid $10, owes $5
    expect(balances.get('bob')).toBe(-500);   // Bob owes $5
  });
});
```

#### Testing Services with Mocks

```typescript
// __tests__/SettlementService.test.ts
import { getSettlementData } from '../service/SettlementService';

describe('SettlementService', () => {
  it('should load data and calculate balances', async () => {
    const mockRepo = {
      getByTripId: jest.fn().mockResolvedValue([/* mock expenses */])
    };

    const result = await getSettlementData('trip-1', { expenseRepository: mockRepo });

    expect(mockRepo.getByTripId).toHaveBeenCalledWith('trip-1');
    expect(result.balances.size).toBeGreaterThan(0);
  });
});
```

### Critical Test Coverage

- **Determinism**: Same inputs must produce same outputs
- **Edge cases**: Zero amounts, missing participants, single-participant trips
- **Conservation laws**: Net positions sum to zero, total paid = total owed
- **Rounding**: Cent distribution uses largest remainder method
- **Integer math**: All amounts in cents (no floating-point errors)

---

## Common Pitfalls

### 1. Business Logic in Repository

**Problem**: Calculation logic mixed with database access

**Solution**: Extract to engine layer

```typescript
// ❌ BEFORE: Logic in repository
export async function getTotalExpenses(tripId: string) {
  const expenses = await db.select()...;
  return expenses.reduce((sum, e) => sum + e.amount, 0); // ❌ Calculation in repo!
}

// ✅ AFTER: Pure engine function
export function sumExpenses(expenses: Array<{ amount: number }>): number {
  return expenses.reduce((sum, e) => sum + e.amount, 0);
}
```

### 2. Screen Calling Repository Directly

**Problem**: UI tightly coupled to data layer

**Solution**: Use hooks that call services

```typescript
// ❌ BEFORE
import { getExpenses } from '@modules/expenses/repository';

function MyScreen() {
  const [expenses, setExpenses] = useState([]);
  useEffect(() => {
    getExpenses(tripId).then(setExpenses); // ❌ Direct repository call
  }, [tripId]);
}

// ✅ AFTER
import { useExpenses } from '@modules/expenses/hooks/use-expenses';

function MyScreen() {
  const { expenses } = useExpenses(tripId); // ✅ Uses hook
}
```

### 3. Circular Dependencies

**Problem**: Module A imports B, B imports A

**Solution**: Use dependency inversion or direct type imports

```typescript
// ❌ BEFORE: Circular dependency
// repository/index.ts
import { ExpenseService } from '../service/ExpenseService'; // ❌

// ✅ AFTER: Dependency inversion
// service/types.ts
export interface IExpenseRepository { ... }

// repository/expense-repository-impl.ts
import type { IExpenseRepository } from '../service/types'; // ✅
```

### 4. setState Inside useMemo

**Problem**: Causes infinite render loops

**Solution**: Use useEffect for side effects

```typescript
// ❌ BEFORE: setState in useMemo
const result = useMemo(() => {
  setError(null); // ❌ Infinite loop!
  return doWork();
}, [deps]);

// ✅ AFTER: useEffect for side effects
const result = useMemo(() => {
  try {
    return { data: doWork(), error: null };
  } catch (e) {
    return { data: null, error: e };
  }
}, [deps]);

useEffect(() => {
  setError(result.error); // ✅ Side effect in useEffect
}, [result.error]);
```

### 5. Non-Deterministic Sorting

**Problem**: Inconsistent output order

**Solution**: Always sort by stable identifier

```typescript
// ❌ BEFORE: Unsorted (order depends on insertion)
return balances;

// ✅ AFTER: Deterministic sort by ID
return balances.sort((a, b) => a.participantId.localeCompare(b.participantId));
```

### 6. Floating-Point Math

**Problem**: Rounding errors (0.1 + 0.2 !== 0.3)

**Solution**: Use integer math (cents)

```typescript
// ❌ BEFORE: Floating-point
const total = 10.50 + 5.25; // 15.75 (but might be 15.749999999)

// ✅ AFTER: Integer cents
const total = 1050 + 525; // 1575 cents ($15.75)
```

---

## Migration Guide

### Refactoring Existing Modules

When refactoring a module to follow these patterns:

1. **Identify business logic** in repositories/services
2. **Extract pure functions** to engine layer
3. **Create service layer** for orchestration
4. **Update repositories** to be CRUD-only
5. **Create hooks** for React integration
6. **Update screens** to use hooks

### Step-by-Step Example

#### Before: Logic in Repository

```typescript
// repository/index.ts
export async function getSettlement(tripId: string) {
  const expenses = await db.select()...;

  // Business logic in repository ❌
  const balances = new Map();
  for (const expense of expenses) {
    // ... calculation logic
  }

  return balances;
}
```

#### After: Three-Layer Separation

```typescript
// 1. ENGINE: Pure calculation
// engine/calculate-balances.ts
export function calculateBalances(expenses: Expense[]): Map<string, number> {
  const balances = new Map();
  // ... pure calculation logic
  return balances;
}

// 2. SERVICE: Orchestration
// service/SettlementService.ts
import { calculateBalances } from '../engine/calculate-balances';

export async function getSettlement(
  tripId: string,
  deps: { expenseRepository: IExpenseRepository }
) {
  const expenses = await deps.expenseRepository.getByTripId(tripId);
  return calculateBalances(expenses);
}

// 3. HOOK: React integration
// hooks/use-settlement.ts
export function useSettlement(tripId: string) {
  const [data, setData] = useState(null);

  useEffect(() => {
    getSettlement(tripId, { expenseRepository }).then(setData);
  }, [tripId]);

  return data;
}

// 4. SCREEN: UI only
// screens/SettlementScreen.tsx
export function SettlementScreen({ tripId }) {
  const data = useSettlement(tripId);
  return <View>...</View>;
}
```

---

## Automated Enforcement

Architecture rules are enforced by:

### 1. dependency-cruiser

Validates module dependency rules at build time:

```bash
npm run arch-test        # Check violations
npm run arch-test:graph  # Generate SVG diagram
npm run arch-test:html   # Generate HTML report
```

**Configuration**: [.dependency-cruiser.js](.dependency-cruiser.js)

**24 rules** including:
- Engine cannot import from repository/service/hooks
- Repository cannot import from service (except types)
- No circular dependencies
- Utils cannot import from modules

### 2. ESLint Custom Rules

Prevents common anti-patterns:

- `no-manual-error-creation`: Enforces `createAppError()` usage
- `no-inline-fx-conversion`: Enforces `convertCurrency()` usage
- `no-direct-engine-imports`: Prevents engine functions in non-engine code

**Configuration**: [eslint-rules/](eslint-rules/)

### 3. CI Integration

Architecture tests run before ESLint in CI:

```yaml
# .github/workflows/eslint.yml
- name: Run architecture tests
  run: npm run arch-test
```

**Result**: PRs cannot merge with architecture violations.

---

## Summary

| Principle | Rule | Enforcement |
|-----------|------|-------------|
| **Pure Engine** | Zero dependencies | dependency-cruiser |
| **Service Orchestration** | No business logic | Code review |
| **Repository CRUD** | No calculations | Code review |
| **Hook Integration** | React bridge only | Code review |
| **Screen Thin UI** | No repository/service imports | dependency-cruiser |
| **Centralized Utils** | Single source of truth | ESLint custom rules |
| **No Circular Deps** | Dependency inversion | dependency-cruiser |

---

## Further Reading

- [CLAUDE.md](../CLAUDE.md) - Project instructions for AI assistants
- [AGENTS.md](../AGENTS.md) - Role-based agent coordination
- [Settlement Module](../src/modules/settlement) - Gold standard implementation
- [REFACTOR_ROADMAP.md](../REFACTOR_ROADMAP.md) - Codebase hardening plan
