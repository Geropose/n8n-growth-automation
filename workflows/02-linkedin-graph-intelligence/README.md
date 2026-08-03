# 02 · LinkedIn Graph Intelligence

Estimates whether one person could plausibly be introduced to another through LinkedIn, by building an engagement graph — who consistently reacts to whose posts — and scoring the people at the top of it. Built to suggest relevant introductions between attendees at an event.

**3 workflows · 66 nodes · ~47 KB of JavaScript**

| File | Nodes | Role |
|---|---|---|
| `01-profile-scoring-orchestrator.json` | 28 | Parent: scrape posts and reactions, rank engagers, score profiles |
| `02-interactor-profile-enrichment.json` | 29 | Child: deep-scrape a profile and fan it out into 7 tables |
| `03-post-scraper.json` | 9 | Event-scoped post collection, webhook-triggered |

## How it works

The orchestrator takes a `profile_id`, scrapes that person's recent posts through Apify, and keeps only original posts — reshares and comments are excluded so engagement reflects real content. For each post it scrapes every reaction and writes the reactors to `linkedin_interacciones`.

Ranking is then delegated to Postgres: a view (`vista_ranking_personas_cercanas`) aggregates interactions per actor, and n8n just reads the sorted result, keeps the top 15, and passes the top 5 to the child workflow. Doing the grouping in the database rather than a Code node keeps n8n from loading the full interaction set into memory.

The child workflow deep-scrapes each of those profiles and normalizes the payload across `interactuadores_experiences`, `_education`, `_projects`, `_certifications`, `languages`, and a `companies` upsert — resolving foreign keys as it goes.

## Scoring model

Two factors, each 0–3:

| Factor | Signal | Bands |
|---|---|---|
| Digital influence | Follower count | 0: <1k · 1: 1k–3k · 2: 3k–10k · 3: 10k+ |
| Wealth proxy | Years of experience | 0: <3 · 1: 3–6 · 2: 6–15 · 3: 15+ |

Years of experience come from the earliest valid `start_date` across all scraped roles, computed with month-level precision. Follower thresholds are read from a database config table keyed by `clave`, not hardcoded — operators could retune qualification without touching n8n. Profiles below the minimum are still recorded, flagged false, and skipped before any post-scraping credits are spent.

## Notable code

- **`Locations`** (15 KB) normalizes free-text locations to ISO-3166-1 alpha-2. Builds dictionaries at runtime from `Intl.DisplayNames` in English and Spanish, layers a hand-maintained alias table (`EEUU`, `Reino Unido`, `Côte d'Ivoire`), strips diacritics, and memoizes on `globalThis` so the cost is paid once per process rather than once per item.
- **`Gate Profile Insert`** (63 lines) wraps every cross-node reference in `try/catch`, because in n8n referencing a node that did not execute on the current branch throws rather than returning null. It resolves whether the company was inserted, found or genuinely absent, and emits a debug object explaining its reasoning.

## Known issues

- **#8** — `02-interactor-profile-enrichment` references `$('Webhook')`, a node that does not exist in that workflow; the `event_participants` branch is dead. Likely copied from `03-post-scraper`.
- **#9** — `total_seguidores_instagram` is hardcoded to `0`, so the influence score is effectively single-signal.
- **#10** — "wealth" is inferred purely from years of experience — a crude proxy behind a confident-sounding name.

Full detail in [ARCHITECTURE.md](../../docs/ARCHITECTURE.md#02--linkedin-graph-intelligence).

## Dependencies

Supabase · Apify (`apimaestro/linkedin-profile-posts`, `apimaestro/linkedin-profile-detail`, `harvestapi/linkedin-post-reactions`, `harvestapi/linkedin-company`)
