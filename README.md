# Lead Scoring Dashboard — Overview

> **Showcase only.** Runtime source is private: `lead-intelligence`.  
> Screenshots are anonymized (no identifiable lead rows).

**Streamlit rep portal** for scoring, SLA aging, and fair lead assignment on top of a shared Google Sheets master — fed by Refrens CRM exports from the Relive Cure ops stack.

This is the **assignment layer**: reps pick the next best lead atomically. The broader **CRM Analytics** dashboard (private `relive-cure-dashboard`) is where funnel health, rep performance, and loss analysis live at scale.

---

## What it is

Admin / rep tool that:

- Ingests **Refrens CSV** exports → normalizes → upserts to a shared sheet
- Scores every lead for **intent band** (High / Medium / Low)
- Computes **SLA pressure** on high-intent leads
- Lets reps **atomically pick** the next lead — no double-claim
- Surfaces **recoverable** lost/declined leads worth another attempt

---

## How scoring works

Requires **≥3 of 5 fields** present (`reason`, `timeline`, `city`, `call_outcome`, `consultation_status`) — otherwise band = **Insufficient Data**.

| Component | Max pts | Logic |
|-----------|---------|-------|
| Medical reason | 40 | Power mention=40, medical=35, lifestyle=25, cosmetic=15, exploring=5 |
| Timeline | 20 | 7–15 days=20, 30 days=16, 1–3 months=10, 3–6 months=5 |
| Location | 10 | Core cities (Mumbai, Surat, Indore, Pune)=10, else=6 |
| Conversation quality | ~40 | Call outcome, consultation status, objection type |

**Bands:**

| Score | Band | Lead state |
|-------|------|------------|
| ≥70 | High | High Intent |
| 40–69 | Medium | Follow-up |
| <40 | Low | Follow-up |

> **Note:** WhatsApp bot uses a separate live score (`parameters_completed` + hot/callback bonuses) inside `relive-cure-backend`. This board scores **Refrens export rows** for rep prioritization — different inputs, same goal.

---

## SLA & sorting

- `lead_age_days` computed from `last_refresh`
- **High** intent + age ≥7 days → `URGENT` 🔴
- High intent + age <7 days → `WITHIN_SLA` 🟢

**Sort order:** SLA rank → intent band → score descending.

Reps always see the most pressured high-intent leads first.

---

## Dashboard views (4 tabs)

| Tab | Who | What |
|-----|-----|------|
| **Rep Drawer** | Sales rep | Login → priority-sorted unpicked leads → Pick Lead |
| **My Leads** | Sales rep | Leads already claimed by this rep |
| **Recoverable Leads** | Any rep | High/Medium leads that were lost, declined, or never offered consultation |
| **Admin** | Ops | Upload Refrens CSV → run scoring → upsert sheet |

Each lead card shows: phone, city, intent band + score, timeline, reason, objection, consultation status — plus a **coaching hint** (timing objection → urgency, cost → ROI reframe, etc.).

**Assignment:** `atomic_pick()` row-locks via Google Sheets `picked` / `picked_by` / `picked_at`. Admin re-upload never overwrites protected pick fields.

---

## Where this sits in the analytics stack

```
WhatsApp bot (qualification)          Refrens CRM (source of truth)
         │                                      │
         └──────────────┬───────────────────────┘
                        ▼
              Refrens CSV export
                        ▼
         Lead Intelligence Portal  ← this repo
         (score · SLA · fair pick)
                        │
                        ▼
              Rep calls + consultation
                        │
                        ▼
              CRM Analytics dashboard
         (funnel · rep table · loss analysis)
```

| Layer | Tool | What you see |
|-------|------|----------------|
| **Live qualification** | WhatsApp bot in backend | Real-time params, bot funnel, hot leads |
| **Rep assignment** | Lead Intelligence Portal (this) | Scored cards, SLA badges, atomic pick |
| **Ops analytics** | CRM Analytics in dashboard | 4,900+ leads, conversion funnel, why-we-lose, rep performance |

---

## Screenshot — Rep assignment portal

![Lead Intelligence Portal — rep drawer with scored lead cards](docs/screenshots/rep-portal.png)

*Streamlit rep view: intent band, score, SLA badge, coaching hints, Pick Lead action. Phone/name blurred — representative UI matching production.*

---

## Screenshot — CRM Analytics (where scored leads roll up)

![CRM Analytics — funnel, lead health, rep performance](docs/screenshots/crm-analytics-context.png)

*Production CRM Analytics: KPI row, lead health donut, rep performance table, week-over-week funnel. Same Relive stack — sensitive fields blurred.*

---

## Stack (high level)

Streamlit · Pandas · Google Sheets API · Refrens CSV ingest

---

## Related

- Product overview: [relive-cure](https://github.com/jaskiringg/relive-cure)
- Consultation bot: [lasik-consultation-bot](https://github.com/jaskiringg/lasik-consultation-bot)

## Private source (invite-only)

- `lead-intelligence` — Streamlit app + scoring engine
- `relive-cure-dashboard` — CRM Analytics UI
- `relive-cure-backend` — WhatsApp bot ingest + live scoring

---
*No application source in this repository — showcase README and blurred screenshots only.*
