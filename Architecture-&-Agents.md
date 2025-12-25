# Architecture & Agent Roles

CrewSplit uses a role-based agent coordination system to maintain code quality and separation of concerns.

## Global Standards

- Tech Stack: Expo, TypeScript, SQLite, Drizzle ORM, Zustand
- Colocation: Modules (UI, hooks, state, schema) live together under `/src/modules/<domain>/`.
- Determinism: No hidden business logic; settlement math must be fully auditable.
- Local-First: Sync is optional; amounts calculate from source data.

## Defined Roles

### System Architect

- Role: Enforces structure, data model, and long-term maintainability.
- Responsibilities: Maintains core schema (Trip, Participant, Expense), ensures single source of truth, defines settlement boundaries.

### Modeler

- Role: Owns the financial logic.
- Responsibilities: Implements balance calculations and transaction minimization (greedy algorithm). Ensures all functions are pure and testable with zero UI assumptions.

### UI/UX Engineer

- Role: Turns flows into usable screens.
- Responsibilities: Creates screens and components. Enforces "minimal input" principle (autofill, one-tap toggles). Implements dark-mode-first design.

### Local Data Engineer

- Role: Handles local persistence.
- Responsibilities: Configures SQLite + Drizzle, implements repositories, ensures ACID compliance, handles JSON import/export.

### Sync Implementor (Optional)

- Role: Handles backend syncing if activated.
- Responsibilities: Implements encrypted "shared room" system and conflict resolution.

### QA + Testing Engineer

- Role: Prevents regressions.
- Responsibilities: Writes unit tests for math and integration tests for flows. Enforces determinism.

### Documentation Engineer

- Role: Maintains documentation.
- Responsibilities: Updates whitepapers, schema refs, and API docs.

## Directory Layout

```text
src/
  modules/
    trips/
    participants/
    expenses/
    settlement/
    sync/
  ui/
  store/
  db/
  utils/
```
