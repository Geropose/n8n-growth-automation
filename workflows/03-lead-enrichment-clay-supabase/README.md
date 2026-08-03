# 03 · Lead Enrichment (Clay ↔ Supabase)

Ingests Clay exports, scores and filters leads, round-trips them back through Clay for phone discovery, and writes the results into Supabase. Two client variants of the same architecture are included because their qualification logic differs materially.

**6 workflows · 62 nodes · ~25 KB of JavaScript**

| File | Nodes | Role |
|---|---|---|
| `01-lead-ingest-age-scoring.json` | 11 | Ingest + age estimation from LinkedIn history |
| `02-lead-ingest-segment-scoring.json` | 7 | Ingest + language-segment scoring from name morphology |
| `03-phone-enrichment-clay.json` | 11 | Outbound batch to Clay + inbound result webhook |
| `04-phone-sync-sheets-supabase.json` | 10 | Two scheduled halves syncing Sheets ↔ Supabase |
| `05-batch-queue-manager.json` | 10 | Monthly batching of records into the enrichment queue |
| `06-campaign-dispatcher.json` | 13 | Campaign-driven keyword dispatch to Clay |

## The core constraint

Clay's enrichment is **asynchronous and callback-based**. You POST a batch to a webhook source, Clay runs a provider waterfall that can take minutes to hours, and results arrive later at a webhook you expose. There is no request/response.

Everything else follows from that. The pipeline is split into a send half and a receive half that never talk directly — they communicate only through the database. Records are marked `phone_searched = false` when queued, and the inbound webhook flips them to `true` as results land. A crash on either side loses at most one batch, and re-running is always safe.

`04-phone-sync-sheets-supabase` makes the asynchrony explicit: its two halves run on schedules **two days apart**, which is the SLA the operators gave Clay's waterfall to finish.

## Qualification logic

**Age estimation** (`01`, 398 lines) infers a birth year by classifying each education entry as undergraduate or postgraduate against Spanish and English keyword lists, assuming a typical age at that milestone, and back-calculating — cross-checked against the earliest dated project. It emits a review margin rather than a hard number so borderline records can be flagged instead of dropped.

It also normalizes Unicode mathematical alphanumeric symbols back to ASCII before matching. People style their LinkedIn headlines with characters like 𝐌𝐁𝐀, which look identical to `MBA` but are entirely different code points — without this step every styled degree silently fails to match and the profile gets no estimate at all.

**Segment scoring** (`02`, 254 lines) scores contacts against curated Spanish, Portuguese and Anglophone name lists plus suffix heuristics, returning 0–100. Leads below 40 are excluded.

> **On the segment classifier.** This infers a demographic attribute from a person's name in order to filter a marketing list. It was built for a Spanish-language campaign where language match was the commercial intent, but the mechanism is a proxy for ethnic origin, and combined with the age filter in `01` it amounts to demographic targeting. It is kept here as an accurate record of delivered work — not as a pattern to reuse without first reviewing the legal and ethical constraints of the relevant jurisdiction and industry.

## Known issues

- **#11** — `CURRENT_YEAR = 2026` is hardcoded in the age estimator; ages drift silently once the year turns.
- **#12** — several `Limit` node names contradict their values (`Limite a 300` caps at 50, `Limit - 310` caps at 10). Trust the value, not the name.
- **#13** — no dead-letter path for Clay callbacks that never arrive; those records are retried forever.

## Dependencies

Supabase · Google Sheets · Clay
