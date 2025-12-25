# Participants Queries

This page documents the legacy query file and its current status.

## Location

`src/modules/participants/queries.ts`

## Current Status

- Contains commented stubs only.
- Marked TODO for a future Drizzle-based implementation.
- Not used by the module; repository is the active API.

## Stubbed API (commented)

- `getParticipantsByTripId(tripId)`
- `getParticipantById(id)`
- `createParticipant(input)`
- `updateParticipant(id, input)`
- `deleteParticipant(id)`

## Guidance

If you add new participant data access, implement it in the repository.

## Related Docs

- [[Participants Module Overview]]
- [[Participants Repository]]
