# Mood Ledger requirements

## R1 — Daily mood check-in

The user can select a date, choose one score from 1 to 5, add zero or more mood tags, and write an optional short note.

### Acceptance criteria

- Saving creates or replaces exactly one mood record for the selected date.
- A score is required.
- Revisiting a recorded date restores its score, tags, and note.
- The user can delete a mood record without deleting ledger entries.

## R2 — Local persistence

Mood records and ledger records survive a page reload in the same browser.

### Acceptance criteria

- The state is serialized to a versioned `localStorage` key.
- Import/export includes mood records.
- Clearing data returns the app to its documented demo state.

## R3 — Mood and spending insight

The app joins daily mood scores with daily expense totals and explains the observed difference.

### Acceptance criteria

- Scores 1–2 form the low-mood group.
- Scores 4–5 form the high-mood group.
- The app shows each group’s average daily expense and the absolute difference.
- The explanation changes depending on which group spends more.
- Missing data produces a helpful empty state instead of a misleading conclusion.

## R4 — Fourteen-day visualization

The app shows a compact 14-day view with date, mood, and expense magnitude.

### Acceptance criteria

- The latest relevant date anchors the window.
- Dates without mood or expenses remain understandable.
- The view updates immediately after ledger or mood changes.

## R5 — Privacy

The deployed app must work without login or network storage.

### Acceptance criteria

- No financial or mood data is transmitted by application code.
- The demo data is fictional and described as such in the repository.
