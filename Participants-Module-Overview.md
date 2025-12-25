# Participants Module Overview

This page describes the participants module structure, data model, and entry points.

## Module Location

`src/modules/participants/`

## Structure (Current)

```
src/modules/participants/
  hooks/
  repository/
  screens/
  index.ts
  queries.ts
  types.ts
```

## Schema

Defined in `src/db/schema/participants.ts`.

Fields:

- `id`: primary key (UUID)
- `trip_id`: foreign key to trips (CASCADE on delete)
- `name`: participant name
- `avatar_color`: optional hex color for UI
- `created_at`, `updated_at`: ISO timestamps

## Types

Defined in `src/modules/participants/types.ts`.

- `Participant`
- `CreateParticipantInput`
- `UpdateParticipantInput`

## Routes

- `/trips/[id]/participants` -> `ManageParticipantsScreen`
- `/trips/[id]/participants/[participantId]` -> `ParticipantDetailsScreen`

## Data Flow (Typical)

UI -> hooks -> repository -> SQLite (Drizzle)

- List view uses `useParticipants(tripId)`.
- Mutations call repository CRUD functions.
- Detail view merges participants, expenses, and settlements.

## Entry Points

- [[Participants Repository]]
- [[Participants Hooks]]
- [[Participants Screens]]
- [[Participants Queries]]

## Related Docs

- [[Developer Guidelines]]
- [[Trips]]
