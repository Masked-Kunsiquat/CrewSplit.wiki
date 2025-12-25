# Settlements Index

This page is the entry point for settlement-related documentation.

## Core Documents

1. [[Settlements Summary]] - What settlements are and how they affect balances.
2. [[Settlements Architecture]] - Schema and design rationale.
3. [[Settlements Data Flow]] - Data flow and diagrams.
4. [[Settlements Implementation Guide]] - Step-by-step implementation details.
5. [[Settlements Example]] - End-to-end example for testing.

## Suggested Reading Paths

- **Quick understanding**: Summary → Example
- **Implementation**: Summary → Implementation Guide → Data Flow
- **Architecture review**: Architecture → Data Flow → Summary
- **Testing**: Example → Implementation Guide

## Key Files Reference

### Schema & Database

```
src/db/schema/settlements.ts
src/db/migrations/0005_wealthy_cammi.sql
```

### Types

```
src/modules/settlements/types.ts
```

### Repository

```
src/modules/settlements/repository/SettlementsRepository.ts
```

### Settlement Engine Integration

```
src/modules/settlement/calculate-balances.ts
src/modules/settlement/service/SettlementService.ts
```
