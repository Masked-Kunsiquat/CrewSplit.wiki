# Participants Repository

This page documents the repository API and its behavior.

## Location

`src/modules/participants/repository/index.ts`

## Exports

- `createParticipant(input)`
- `getParticipantsForTrip(tripId)`
- `getParticipantById(id)`
- `updateParticipant(id, patch)`
- `deleteParticipant(id)`
- `ParticipantRepository` (object wrapper)

## Function Details

### createParticipant(input)

- Generates a UUID via `expo-crypto`.
- Writes `createdAt`/`updatedAt` as ISO strings.
- Returns a mapped `Participant` object.

### getParticipantsForTrip(tripId)

- Loads all participants for a trip.
- Returns an array with `avatarColor` undefined when null in DB.

### getParticipantById(id)

- Returns `null` if not found.
- Logs a warning when missing.

### updateParticipant(id, patch)

- Supports `name` and `avatarColor` updates.
- Always updates `updatedAt`.
- Throws if the participant is not found.

### deleteParticipant(id)

- Hard delete by ID.
- Can fail if foreign key constraints are enforced by referencing tables.

## Mapping Behavior

`mapParticipant` normalizes DB rows into the domain type:

- Converts `avatarColor` null -> undefined
- Preserves `createdAt`

## Logging

Uses `participantLogger` to log create, update, delete, and fetch actions.

## Related Docs

- [[Participants Module Overview]]
- [[Participants Hooks]]
