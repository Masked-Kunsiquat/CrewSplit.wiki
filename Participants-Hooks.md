# Participants Hooks

This page documents the hooks used by the participants module.

## Location

`src/modules/participants/hooks/`

## Query Hook

### useParticipants(tripId)

- Loads participants for a trip.
- Returns `{ participants, loading, error, refetch }`.
- Uses shared `useQuery` and calls `getParticipantsForTrip`.
- When `tripId` is null, returns an empty list.

## Mutation Hooks

### useAddParticipant()

- Returns `{ add, loading, error }`.
- Calls `createParticipant` and returns the created participant.

### useUpdateParticipant()

- Returns `{ update, loading, error }`.
- Calls `updateParticipant` and returns the updated participant.

### useRemoveParticipant()

- Returns `{ remove, loading, error }`.
- Calls `deleteParticipant`.
- Removal can fail if the participant is referenced by expenses or splits.

## Usage Example

```tsx
const { participants, loading, error, refetch } = useParticipants(tripId);
const { add } = useAddParticipant();

await add({ tripId, name: "Alex", avatarColor: "#FF6B6B" });
refetch();
```

## Notes

- `ManageParticipantsScreen` uses repository calls directly, not the mutation hooks.
- Hooks return `Error | null` to allow UI-level messaging.

## Related Docs

- [[Participants Module Overview]]
- [[Participants Repository]]
