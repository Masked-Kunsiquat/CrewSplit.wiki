# FX Schema Design

This page outlines the database architecture for the multi-currency system.

**Responsible Agent:** SYSTEM ARCHITECT

## Schema Overview

### Entity Relationship Diagram
```mermaid
erDiagram
    TRIPS ||--o{ FX_RATE_SNAPSHOTS : "has"
    FX_RATES ||--o{ FX_RATE_SNAPSHOTS : "referenced_by"

    FX_RATES {
        uuid id PK
        string base_currency
        string quote_currency
        real rate
        string source
        string fetched_at
        int priority
        boolean is_archived
    }

    FX_RATE_SNAPSHOTS {
        uuid id PK
        uuid trip_id FK
        uuid fx_rate_id FK
        string snapshot_type
    }