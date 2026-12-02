# Mood Ledger design

## Data model

Mood state is a map keyed by ISO date:

```js
{
  "2026-12-02": {
    "score": 4,
    "tags": ["开心"],
    "note": "给账本加了心情功能，试试"
  }
}
```

Transactions retain the ledger’s compact `MMDD` date representation. Analysis normalizes both sources to a month/day key within the active calendar year.

## Computation

1. Sum expense transactions by day.
2. Join each mood record to that day’s expense total.
3. Partition joined rows into low mood (1–2) and high mood (4–5).
4. Compute average expense for each non-empty partition.
5. Render the difference and a gentle natural-language observation.

## UI composition

- The existing ledger remains the primary surface.
- The mood card provides date, score, tags, note, save, and delete controls.
- The insight card places summary statistics above the 14-day timeline.
- Color reinforces mood level but text and emoji preserve meaning without color.

## Safety and privacy

There is no remote API. State is stored locally, and exports only happen after an explicit user action.
