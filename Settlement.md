# Settlement

Settlements show how much each person owes or is owed, and suggest minimal payments to close the trip.

## Balances

- A positive balance means the person is owed money.
- A negative balance means the person owes money.
- Balances are calculated from all expenses and splits, with no hidden adjustments.

## Suggested payments

CrewSplit uses a deterministic, greedy minimization algorithm:

1. Separate creditors and debtors.
2. Match the largest amounts first.
3. Produce a stable list of payments.

These are suggestions. You can still settle however you like.

## Audit trail

Each settlement line can be traced back to the expenses that created it. This keeps everything explainable and reproducible.
