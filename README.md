# Tide Ledger · Mood Edition

Tide Ledger is a local-first personal finance journal that connects daily spending with emotional context. Instead of treating every transaction as an isolated number, the Mood Edition helps people notice whether stress, fatigue, calm, or joy changes how they spend.

**Kiroween 2026 category:** Frankenstein — personal finance and emotional wellness stitched into one private, offline-first experience.

## Live app

https://tide-ledger-ivory.vercel.app

## What it does

- Records income, expenses, and transfers across multiple accounts.
- Replays balances chronologically and groups entries by day.
- Adds a five-level daily mood check-in with tags and an optional note.
- Compares average spending on low-mood and high-mood days.
- Visualizes the latest 14 days of mood and spending together.
- Searches, imports, and exports ledger data.
- Stores everything in the browser with `localStorage`; no account or backend is required.
- Supports light/dark presentation and responsive desktop/mobile layouts.

The repository includes fictional demo entries so judges can immediately explore the analysis. They are not real financial records. Use **Clear data** in the app to start fresh.

## Run locally

No build step is required.

```bash
python3 -m http.server 8080
```

Open `http://localhost:8080`.

## How Kiro was used

Kiro was used to turn the product idea into an explicit feature spec, reason through the local-first data model, define the mood-to-spending analysis, and keep implementation tasks tied to acceptance criteria. The checked-in [`.kiro`](.kiro/) directory contains the steering documents and the feature specification used for this iteration.

The most useful part of the workflow was moving from a vague request — “make a mood version of the ledger” — to testable behavior: one mood record per date, deterministic updates and deletion, a 14-day joined view, and a clear explanation when the data is insufficient.

## Hackathon disclosure

The basic Tide Ledger interface predates the Kiroween 2026 submission period. The Mood Edition project incorporates that pre-existing ledger as its disclosed foundation. The mood check-in, mood persistence, mood-and-spending correlation, demo dataset, insight cards, and related product specification were created during the submission period.

## Privacy

All data stays in the current browser unless the user explicitly exports it. The deployed app has no analytics, login, remote database, or financial institution integration.

## License

[MIT](LICENSE)
