# Lead Scoring Dashboard — Overview

> **Showcase only.** Runtime source is private: `lead-intelligence`.  
> Screenshots are anonymized shells (no identifiable lead rows).

Streamlit board for **scoring, SLA aging, and fair lead assignment** on top of a shared spreadsheet master list.

## What it is

Admin / rep tool that:

- Ingests CSV / sheet rows into a normalized master
- Scores leads for priority
- Tracks aging / SLA pressure
- Lets reps **atomically pick** the next lead (no double-claim)

## How it works

```
CSV / sheet export
    → normalize + upsert
    → score + SLA compute
    → rep login picks next available lead
```

## Screenshot (redacted)

![Analytics shell](docs/screenshots/analytics-shell.png)

## Stack (high level)

Streamlit · Pandas · Google Sheets API

## Related

- Product overview: [relive-cure](https://github.com/jaskiringg/relive-cure)
- Consultation bot overview: [lasik-consultation-bot](https://github.com/jaskiringg/lasik-consultation-bot)

---
*No application source in this repository.*
