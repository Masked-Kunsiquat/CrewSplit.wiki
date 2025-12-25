# Settlements Summary

This page describes how settlement payments work and how they affect balances.

## Purpose

Settlements let people record real payments after expenses are split. They reduce debts without changing the original expenses or splits.

## Core Concepts

- **Expense splits** define who owes what.
- **Settlements** record who paid whom to reduce those debts.
- **Balances** are recalculated from expenses, splits, and settlements every time.

## Data Model (High Level)

A settlement record includes:

- `trip_id`, `from_participant_id`, `to_participant_id`
- Optional `expense_split_id` to link a payment to a specific split
- Original currency and amount
- Converted amount in trip currency (used for math)
- Payment date, optional description, and method

## Balance Adjustments

Settlements adjust balances deterministically:

- The payer's debt is reduced.
- The receiver's credit is reduced.

This is modeled as a balance adjustment, not a new expense.

## Currency Handling

- Store both original and converted amounts.
- Use converted amounts for all calculations.
- Display original and converted amounts for transparency.

## UI Implications

- **General payments**: `expense_split_id` is empty.
- **Expense-specific payments**: link to a split to show partial/paid status.
- Suggested settlements are recommendations; recorded settlements are actual payments.

## Auditability

Every balance can be traced back to expenses, splits, and settlements. The same inputs always produce the same outputs.
