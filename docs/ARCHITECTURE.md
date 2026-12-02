# Architecture

This document describes how the four systems in this repository are built, why they are built that way, and where they fall short. It is written against the workflow JSON as it exists in `workflows/` — where the code and the original intent disagree, the disagreement is called out rather than smoothed over.

**Scale:** 16 workflows, 269 nodes, ~99 KB of hand-written JavaScript across 21 Code nodes, 22 Supabase tables and views, 9 external APIs.

---

## Table of contents

- [System map](#system-map)
- [01 · WhatsApp RAG Agent](#01--whatsapp-rag-agent)
- [02 · LinkedIn Graph Intelligence](#02--linkedin-graph-intelligence)
- [03 · Lead Enrichment](#03--lead-enrichment)
- [04 · Outbound Prospecting](#04--outbound-prospecting)
- [Cross-cutting patterns](#cross-cutting-patterns)
- [Architecture Decision Records](#architecture-decision-records)
- [Known limitations](#known-limitations)
- [What I would do differently](#what-i-would-do-differently)

---

## System map

```mermaid
flowchart LR
    subgraph s1["01 · WhatsApp RAG Agent"]
        direction TB
        a1["Form upload"] --> a2["LlamaParse OCR"]
        a2 --> a3["Token splitter<br/>300 / 30"]
        a3 --> a4["Gemini embeddings"]
        a4 --> a5["Pinecone index"]
        b1["Meta webhook"] --> b2["Contact upsert<br/>Supabase + Chatwoot"]
        b2 --> b3["Redis buffer<br/>10s debounce"]
        b3 --> b4["LangChain agent<br/>Gemini"]
        a5 -.retrieval tool.-> b4
        b4 --> b5["Reply or escalate"]
    end

    subgraph s2["02 · LinkedIn Graph Intelligence"]
        direction TB
        c1["Profile queue"] --> c2["Scrape posts"]
        c2 --> c3["Scrape reactors"]
        c3 --> c4["Rank by engagement<br/>SQL view"]
        c4 --> c5["Top N → child flow"]
        c5 --> c6["Deep profile scrape"]
        c6 --> c7["Fan-out to 7 tables"]
        c7 --> c8["Score: influence + seniority"]
    end

    subgraph s3["03 · Lead Enrichment"]
        direction TB
        d1["Clay export → Sheets"] --> d2["Score and filter"]
        d2 --> d3["Supabase leads"]
        d3 --> d4["POST batch to Clay"]
        d4 -.async webhook.-> d5["Phone results in"]
        d5 --> d3
    end

    subgraph s4["04 · Outbound Prospecting"]
        direction TB
        e1["City list"] --> e2["Apify: places + Apollo"]
        e2 --> e3["Persist raw"]
        e3 --> e4["Filter by institution type"]
        e4 --> e5{"Has email?"}
        e5 -->|yes| e6["Hunter.io verify"]
        e5 -->|no| e7["Crawl site for contacts"]
        e7 --> e6
        e6 --> e8["Instantly.ai sequence"]
    end
```

---

## 01 · WhatsApp RAG Agent

**Folder:** [`workflows/01-whatsapp-rag-agent/`](../workflows/01-whatsapp-rag-agent/) — 1 workflow, 37 nodes
**Status:** ran in production against real users. The exported snapshot has disconnected branches; see [Known limitations](#known-limitations).

A conversational agent that answers health-insurance policy questions over WhatsApp, grounded in PDF documents that an operator uploads through a form.

### Ingestion path

| Stage | Node | Technology | Authorship |
|---|---|---|---|
| Upload | `On form submission` | n8n Form Trigger | Config |
| OCR | `Document Upload` → `Get Job Status` → `Get Job Result` | LlamaParse (async job + 3s polling loop) | **Original** (polling loop) |
| Chunking | `Token Splitter1` — 300 tokens, 30 overlap | LangChain token splitter | Config |
| Embedding | `Embeddings Google Gemini` | Gemini | Third-party |
| Storage | `Pinecone Vector Store1` (insert mode) | Pinecone | Third-party |

The OCR step is asynchronous: LlamaParse returns a job ID, and the workflow polls status on a 3-second `Wait` loop until it reports `SUCCESS`, then fetches the parsed text. This is a hand-built retry loop, not a platform feature.

### Runtime path

**Input:** Meta WhatsApp Cloud API webhook (POST). **Output:** a WhatsApp text message, or a Chatwoot conversation for human handoff.

1. **Verification** — a separate GET webhook echoes `hub.challenge` back to Meta, the standard Cloud API handshake.
2. **Message filter** — `is Message?` checks that `entry[0].changes[0].value.messages[0]` exists, discarding delivery-status callbacks. Non-text messages get a canned "text only" reply.
3. **Contact resolution** — looks up `whatsapp_id` in the Supabase `contacts` table. New contacts are created in Supabase, then in Chatwoot, and the Chatwoot conversation ID is written back to Supabase so the two systems stay linked. New contacts also receive a welcome message.
4. **Debounce buffer** — the message is pushed onto a Redis list, the flow waits 10 seconds, then reads the list back. If the last item still equals the message that started this execution, no newer message arrived and this execution proceeds; otherwise it terminates via `No Operation`. The winning execution joins the buffered messages into a single prompt and deletes the key. This turns a burst of short messages into one coherent turn.
5. **Agent** — a LangChain conversational agent on Gemini, with the Pinecone index attached as a `retrieve-as-tool` retrieval tool.
6. **Escalation** — an `If` node checks whether the model output contains `"human agent"`, which the system prompt instructs the model to emit verbatim when a user asks for a person or the question is out of scope.

### System prompt design

The prompt is original and enforces four constraints: retrieved documents are the only source of truth; relevance must be verified before answering rather than assumed from keyword overlap; costs and figures must be quoted exactly; and no medical advice under any circumstance. It also instructs the model to detect and mirror the user's language, and defines two exact escalation strings — one for "information not found", one for "user requested a human" — which the downstream `If` node keys on.

Coupling routing logic to a natural-language substring is fragile. A structured output field would be the correct design; see [ADR-007](#adr-007--string-matching-for-human-escalation).

---

## 02 · LinkedIn Graph Intelligence

**Folder:** [`workflows/02-linkedin-graph-intelligence/`](../workflows/02-linkedin-graph-intelligence/) — 3 workflows, 66 nodes
**Status:** delivered. `03-post-scraper` is the only workflow in this repository exported in an active state.

The purpose of this system is to estimate whether a given person could plausibly be introduced to another person through LinkedIn, and to surface the most promising candidates when both attend the same event. It does that by building an engagement graph — who consistently reacts to whose posts — and then enriching and scoring the people at the top of that graph.

### Parent flow — `01-profile-scoring-orchestrator` (28 nodes)

**Input:** a `profile_id`, passed in by another workflow. **Output:** rows in `personas`, `linkedin_posts`, `linkedin_interacciones`, `ranking_personas_cercanas`.

1. Load the profile from `profiles`; branch on whether it already exists in `personas`.
2. Scrape the profile's recent posts via Apify (`apimaestro/linkedin-profile-posts`, limit 4), keeping only `post_type == "regular"` — reshares and comments are excluded so the engagement signal reflects original content.
3. For each post, scrape reactions via Apify (`harvestapi/linkedin-post-reactions`) and write every reactor to `linkedin_interacciones`.
4. Read `vista_ranking_personas_cercanas` — a SQL view that aggregates interactions per actor — sort by `posts_interactuados` descending, take the top 15, persist to `ranking_personas_cercanas`, then take the top 5 and hand them to the child workflow.

Pushing the ranking aggregation into a Postgres view rather than a Code node means the expensive grouping happens in the database and n8n only moves the result set.

### Scoring model — `Verificar Mínimo y Calcular Scores` (Code node, 181 lines)

Two independent factors, each on a 0–3 scale:

| Factor | Signal | Bands |
|---|---|---|
| Digital influence | LinkedIn / Instagram follower count | 0: <1k · 1: 1k–3k · 2: 3k–10k · 3: 10k+ |
| Wealth proxy | Years of professional experience | 0: <3 · 1: 3–6 · 2: 6–15 · 3: 15+ |

Years of experience are derived by `Obtener experiencia` (86 lines), which finds the earliest valid `start_date` across all scraped roles and computes elapsed time with month-level precision.

Minimum follower thresholds are **not hardcoded** — they are read from a database config table keyed by `clave` (`min_seguidores_linkedin`, `min_seguidores_instagram`), with a code-level fallback of 1000. Profiles below the minimum are still inserted, flagged false, and the flow terminates for them without spending scrape credits on posts.

### Child flow — `02-interactor-profile-enrichment` (29 nodes, 37 KB of JS)

**Input:** interactor rows, via `executeWorkflowTrigger`. **Output:** rows across 7 tables.

For each interactor: normalize the profile URL, check `interactuadores` for an existing record, and if new, deep-scrape the full profile (`apimaestro/linkedin-profile-detail`). The scraped payload is then fanned out into `interactuadores_experiences`, `_education`, `_projects`, `_certifications`, and `languages`, plus a `companies` upsert.

Two pieces of this flow are worth calling out:

- **`Gate Profile Insert`** (63 lines) wraps every cross-node reference in `try/catch` helpers, because in n8n a reference to a node that did not execute on this branch throws rather than returning null. The gate resolves whether the company was inserted, found, or genuinely absent, and emits both a boolean decision and a debug object explaining how it got there.
- **`Locations`** (15 KB) normalizes free-text location strings to ISO-3166-1 alpha-2. It builds lookup dictionaries at runtime from `Intl.DisplayNames` in both English and Spanish, layers on a hand-maintained alias table (`EEUU`, `Reino Unido`, `Côte d'Ivoire`, …), strips diacritics for matching, and memoizes the dictionaries on `globalThis` so the build cost is paid once per n8n process rather than once per item.

---

## 03 · Lead Enrichment

**Folder:** [`workflows/03-lead-enrichment-clay-supabase/`](../workflows/03-lead-enrichment-clay-supabase/) — 6 workflows, 62 nodes
**Status:** delivered. Two client variants of the same architecture are included, because their qualification logic differs materially.

The defining constraint here is that Clay's enrichment is **asynchronous and callback-based**: you POST a batch of records to a Clay webhook source, Clay runs a provider waterfall, and results arrive later at a webhook you expose. There is no request/response. The pipeline is therefore split into a send half and a receive half that communicate only through the database.

```mermaid
sequenceDiagram
    participant Cron as Schedule Trigger
    participant N8N as n8n
    participant DB as Supabase
    participant Clay as Clay

    Cron->>DB: SELECT leads WHERE phone_searched = false
    DB-->>N8N: up to 1250 rows
    N8N->>N8N: dedupe, limit to batch size
    loop each batch of 15
        N8N->>Clay: POST records to webhook source
        N8N->>N8N: Wait 3s
    end
    Note over Clay: provider waterfall runs<br/>minutes to hours
    Clay->>N8N: POST results to inbound webhook
    N8N->>DB: UPDATE phone_number, phone_status,<br/>phone_searched = true
```

### Qualification logic

| Workflow | Code node | Size | What it does |
|---|---|---|---|
| `01-lead-ingest-age-scoring` | `Categorizacion Edad` | 398 lines | Estimates age from LinkedIn education and project dates |
| `02-lead-ingest-segment-scoring` | `Categorizacion Latinos` | 254 lines | Scores likely Spanish/Portuguese-speaking contacts from name morphology |

**Age estimation** infers a birth year by classifying each education entry as undergraduate or postgraduate (keyword lists in Spanish and English), assuming a typical age at that milestone, and back-calculating. It cross-checks against the earliest dated project. It includes a Unicode normalizer that maps mathematical alphanumeric symbols — the 𝐛𝐨𝐥𝐝 and 𝑖𝑡𝑎𝑙𝑖𝑐 styling people paste into LinkedIn headlines — back to ASCII before any keyword matching, because otherwise every styled degree name silently fails to match. It emits a review margin rather than a hard number, so borderline records can be flagged instead of silently dropped.

**Segment scoring** classifies contacts by surname and given-name morphology against curated Spanish, Portuguese and Anglophone name lists, plus suffix heuristics (`-ez`, `-eiro`), returning a 0–100 score. Leads scoring below 40 are excluded.

> **Note on the segment classifier.** This infers a demographic attribute from a person's name in order to filter a marketing list. It was built for a Spanish-language campaign where language match was the commercial intent, but the mechanism is a proxy for ethnic origin, and combined with the age filter in the sibling workflow it constitutes demographic targeting. It is retained here as an accurate record of the delivered work; it is not a pattern to reuse without reviewing the legal and ethical constraints of the jurisdiction and industry involved.

### Supporting flows

- **`05-batch-queue-manager`** — reads the "people to process" sheet, filters on a `Procesado` flag, appends unprocessed rows to an enrichment sheet in batches, marks them processed, and clears the staging sheet on the next monthly run. This is a queue implemented in Google Sheets, chosen so the client could inspect and correct the queue directly.
- **`04-phone-sync-sheets-supabase`** — two independent scheduled halves running two days apart: one pushes leads needing phones from Supabase to a sheet, the other reads Clay's results back and updates Supabase. The gap is deliberate — it is the SLA the operators gave Clay's waterfall to finish.
- **`06-campaign-dispatcher`** — reads `campaigns` rows with `status = 'pendiente'`, sends each campaign's `job_titles` keywords to Clay, and marks the campaign complete.

---

## 04 · Outbound Prospecting

**Folder:** [`workflows/04-outbound-prospecting/`](../workflows/04-outbound-prospecting/) — 6 workflows, 104 nodes
**Status:** delivered; the earliest and least tidy of the four systems. Contains orphaned nodes from iteration.

An end-to-end pipeline from "list of cities" to "leads loaded into an email sequence", targeting higher-education institutions.

### Flow

1. **Seed** — read target cities from a sheet, loop one at a time.
2. **Scrape** — Apify Google Places for institutions, then Apollo for decision-makers at those institutions.
3. **Persist immediately** — raw results are appended to a sheet *before* any filtering. See [ADR-001](#adr-001--persist-raw-scraper-output-before-transformation).
4. **Filter** — keep records whose title matches `University`, `College`, or `Institute`. A sticky note in the original explains this: the same kind of institution is named three different ways, so a single keyword would silently drop a third of the market.
5. **Branch on email presence** — `03-validation-router` sends contacts with an email to Hunter.io verification, and contacts without one to a site-crawling branch that tries to discover an address.
6. **Verify** — Hunter.io `email-verifier`; accepted statuses are `deliverable`, `accept_all`, and `valid`. Everything else is written to a rejects sheet rather than discarded, so the reject rate stays measurable.
7. **Activate** — accepted leads are pushed to Instantly.ai as sequence members.

### Contact discovery for missing emails

`Code - Planner` generates up to 40 candidate URLs per domain by combining the origin with 28 conventional contact paths (`/contact`, `/about`, `/directory`, `/faculty`, `/admissions/contact`, …) across both the `www` and apex variants. Each is fetched, and `Code` (190 lines) extracts emails from the returned HTML.

That extractor does more than run a regex. It decodes HTML entities including the `&commat;` / `&period;` obfuscation used to defeat naive scrapers, infers the set of domains legitimately belonging to the site — from the base URL, from emails already found, and from the most frequent absolute-link hostnames — and filters candidates against that allowlist. Base-domain resolution understands compound ccTLDs, so `cs.ox.ac.uk` correctly reduces to `ox.ac.uk` rather than `ac.uk`. Without the allowlist, contact pages return the email addresses of every vendor, CMS provider and accessibility consultant linked in the footer.

`06-firecrawl-contact-extractor` is a parallel implementation of the same goal using Firecrawl's site map and scrape operations instead of the hand-rolled path planner, with a randomized 5–7 second delay between requests.

---

## Cross-cutting patterns

**Claim–process–mark.** Every scheduled pipeline reads only records whose processed flag is false, and sets the flag as part of the same pass. Re-running is safe; a crash costs one batch, not a full run.

**Persist before transform.** Raw API output is written to durable storage the moment it arrives. Transformation reads from that store. A bug downstream is free to fix.

**Explicit rate limiting.** Rather than relying on retry-on-429, the pipelines place `Wait` nodes inside batch loops with delays tuned per provider — 2s for Apollo, 3s for Clay, 60s after Hunter.io bursts, randomized 5–7s for direct site crawling. Several of these nodes are named for their purpose in the original (`Espera - Para no floodear Apollo`, `Espera - Prevee Error por flood`), which is how the intent survived into this document.

**Batch size as a memory budget.** `splitInBatches` sizes are small and deliberate. One node in the original is literally named `Limit por RAM n8n` — the batch ceiling exists because the n8n instance ran out of memory above it, not because the API required it.

---

## Architecture Decision Records

Each record notes whether the rationale was **documented** by the author at the time (in a sticky note or a node name inside the workflow) or **inferred** from the structure of the code. Inferred records are interpretation, not testimony.

### ADR-001 · Persist raw scraper output before transformation
**Source: documented.** Sticky note: *"Dentro de este Spreadsheet guardo todo lo que obtiene el scraper, de este modo, no voy a consumir creditos constantemente."*

- **Context.** Apify actor runs cost money per result. Early iterations re-ran the scraper every time a downstream filter changed.
- **Options.** (a) Single pass: scrape → filter → store. (b) Two-stage: scrape → store raw → read → filter → store filtered.
- **Decision.** Two-stage, with separate sheets for raw and filtered output.
- **Trade-offs.** Doubles storage and adds a read hop. In exchange, iterating on filter logic costs nothing, and the raw tab is an audit trail when a client disputes a result. Given that scrape credits dominated the cost model, this was clearly right.

### ADR-002 · Merge scraper output with verification results instead of chaining
**Source: documented.** Sticky note titled *"Por que el merge"*: *"Si no hacia un merge, no podia usar el ID para actualizar el campo correcto con lo que me devuelve Hunter IO."*

- **Context.** Hunter.io's verifier returns only its own verdict. It does not echo back the row identifier, so the response alone cannot locate the record to update.
- **Options.** (a) Rely on item ordering through the HTTP node. (b) Merge the original record with the API response on a key before writing.
- **Decision.** A `Merge` node rejoins the pre-call record with the response.
- **Trade-offs.** An extra node and an extra branch. Option (a) appears to work until a request fails or the node reorders items, at which point verification results are written to the wrong contacts — a silent corruption that is very hard to notice. This is the single most valuable defensive decision in the outbound pipeline.

### ADR-003 · Split the crawler into a separate flow with its own storage
**Source: documented.** Sticky note: *"El crawler lo voy a tener que pasar en otro flujo y guardarlo en otro spreadsheet y analizarlo de otra manera. Por que se rompe. No se puede o no se como hacer para en una misma tabla spreadsheet guardar datos con campos tan diferentes."*

- **Context.** Google Sheets rows in a single tab must share a column schema. Crawler output and Apollo output have almost nothing in common, and writing both to one tab broke the sheet.
- **Options.** (a) Union schema with mostly-empty columns. (b) Separate sheet per shape. (c) Move to a real database.
- **Decision.** Separate sheet per shape.
- **Trade-offs.** Correct given the constraint, and cheap. It is also the clearest symptom that this pipeline had outgrown Sheets — the later systems in this repository use Supabase for exactly this reason, which makes this note a useful record of *when* the author hit the limit.

### ADR-004 · Widen institution filtering to three keywords
**Source: documented.** Sticky note: *"Dentro del filtro se debe poner en consideracion como se pueden llegar a denominar los edificios a buscar… (University, College, Institute) Que hacen referencia a lo mismo."*

- **Context.** Google Places returns institution names with no type taxonomy usable for this purpose.
- **Decision.** Accept any of three keywords rather than one.
- **Trade-offs.** Increases recall at the cost of precision — "Institute" also matches research institutes and language schools. Precision was recoverable later by a human; recall was not, because unscraped cities were never revisited.

### ADR-005 · Sub-workflow decomposition over one monolithic flow
**Source: inferred** from the `executeWorkflow` topology; no written rationale found.

- **Context.** The outbound pipeline reached 54 nodes in a single canvas, and email validation had two substantially different branches.
- **Options.** (a) One flow with `If` branches. (b) A router flow dispatching to independently runnable sub-workflows.
- **Decision.** (b) — `03-validation-router` dispatches to `04-validation-with-email` or `05-validation-without-email`.
- **Trade-offs.** Sub-workflows can be executed and debugged in isolation with pinned data, which matters when one branch takes 40 HTTP requests per record. The cost is that data flow across the boundary is less visible, and n8n's execution view no longer shows the whole run as one trace. **Inference note:** the benefit above is my reading of why this structure exists; the author did not write it down.

### ADR-006 · Redis list as a message debounce buffer
**Source: inferred** from the node topology; no written rationale found.

- **Context.** WhatsApp users send several short messages in a row. Treating each as a turn produces disjointed replies and multiplies LLM cost.
- **Options.** (a) Answer every message. (b) Fixed wait then concatenate. (c) Debounce: buffer, wait, and only proceed if no newer message arrived.
- **Decision.** (c), using Redis list push / read / delete with a 10-second window.
- **Trade-offs.** Adds a guaranteed 10s latency floor to every reply, and needs Redis. In exchange the model sees the user's complete thought. The implementation as shipped used a fixed key rather than a per-user key, which broke the pattern under concurrency; the key is now derived from the sender's WhatsApp ID — see [Known limitations](#known-limitations).

### ADR-007 · String matching for human escalation
**Source: inferred** from the prompt and the `If` node condition.

- **Context.** The agent must hand off to a human on request or when out of scope.
- **Options.** (a) A structured output field the agent sets. (b) A tool call the agent invokes. (c) Instruct the model to emit an exact sentence and match on a substring.
- **Decision.** (c) — the `If` node tests whether the output contains `"human agent"`.
- **Trade-offs.** Zero additional infrastructure, and it works as long as the model complies exactly. But the escalation string is Spanish prose in the prompt while the matcher tests an English substring, and the prompt simultaneously instructs the model to reply in the user's language — so the trigger is unreliable by construction. Option (a) is what this should be.

### ADR-008 · Configuration thresholds in a database table
**Source: inferred** from the scoring Code node, which reads config rows keyed by `clave` with hardcoded fallbacks.

- **Context.** Follower minimums needed tuning without redeploying workflows.
- **Decision.** Read thresholds from a config table at run time; fall back to literals if absent.
- **Trade-offs.** One more query per run and a second place to look when debugging. It let non-technical operators retune qualification without touching n8n, which for a delivered client system is the right trade.

---

## Known limitations

These are real defects and gaps in the code as shipped, not hypotheticals.

### 01 · WhatsApp RAG Agent

| # | Issue | Impact |
|---|---|---|
| 1 | **RESOLVED** · ~~Redis key is the literal `testuser123`~~ in all three Redis nodes | The debounce buffer was global rather than per-conversation: two users messaging concurrently read each other's buffered text. Was the most serious defect in the repository. **Resolved** by keying all three Redis nodes on `=debounce:{{ $('Respond').item.json.body.entry[0].changes[0].value.contacts[0].wa_id }}`, which scopes the buffer to the sender's WhatsApp ID — the same identifier the contact lookup already uses. |
| 2 | **`Contacto Nuevo?` references `$('Buscar Contacto en DB')`; the node is named `Buscar contacto en BD`** | The expression cannot resolve and throws at run time. Verified programmatically against the node list. |
| 3 | **The export is missing two `main` connections**, at opposite ends of the conversation path: the POST webhook `Respond` declares an output port with zero targets (`"Respond": { "main": [ [] ] }`) so `is Message?` has no inbound edge, and the escalation `If` has no inbound edge either (#4) | The conversation path does not execute at all on import, and the ten expressions reading `$('Respond')` cannot resolve. `Respond → is Message?` is inferable with confidence — payload shape, canvas adjacency and the "Paso 5" sticky note agree — but the parent of `If` is not (#4). Neither edge has been reconstructed: restoring only the certain one would leave the file looking complete while the reply path stayed severed. The author confirms the workflow ran in production, so this export appears to have been captured mid-edit rather than representing the deployed state. |
| 4 | **The escalation `If` node has no inbound edge, and its parent cannot be determined from the file** | Part of #3. Canvas position points to `Respuesta Final` (adjacent, same row); the data shape points to `AI Agent1`. They are not interchangeable: `Respuesta Final` is a `Set` v3.4 without `includeOtherFields`, so it emits only `{response}` and drops `output` — the field both `If` and `Send` read. Wiring the visually obvious edge produces a flow that looks correct, never escalates, and sends empty replies. `Respuesta Final` is itself absent from `connections` and no expression reads it. Left unwired deliberately: an invented edge here is worse than a declared gap. |
| 5 | **`Notificar al equipo - Requiere atencion humana` is an empty `Set` node** | Team notification is a stub. Even with the branch wired, escalation would notify nobody. |
| 6 | **The upload form field is named `Invoice`** | Cosmetic, but it is leftover template scaffolding in a flow that uploads insurance policies. |
| 7 | **No conversation memory** beyond the debounce window | Each turn is independent; the agent cannot resolve "what about that one?" against a previous answer. |

### 02 · LinkedIn Graph Intelligence

| # | Issue | Impact |
|---|---|---|
| 8 | **`02-interactor-profile-enrichment` references `$('Webhook')`, a node that does not exist in that workflow** | The `event_participants` branch is dead. The reference was almost certainly copied from `03-post-scraper`, which does have a `Webhook` node. Verified programmatically. |
| 9 | **`total_seguidores_instagram` is hardcoded to `0`** in the scoring node | The Instagram half of the influence score is inert; the model is effectively single-signal. |
| 10 | **"Wealth" is estimated purely from years of experience** | A crude proxy presented under a name that implies far more precision than the signal supports. |

### 03 · Lead Enrichment

| # | Issue | Impact |
|---|---|---|
| 11 | **`CURRENT_YEAR = 2026` is hardcoded** in the age estimator | Ages drift silently once the year rolls over. Should be `new Date().getFullYear()`. |
| 12 | **`Limit` node names contradict their values** — `Limite a 300` caps at 50, `Limit - 310` caps at 10, `Limite a 1350` caps at 15 | Names were left from earlier tuning. Actively misleading when reading the flow. |
| 13 | **No dead-letter path for Clay callbacks that never arrive** | A record POSTed to Clay whose result is lost stays `phone_searched = false` forever and is retried every cycle. |

### 04 · Outbound Prospecting

| # | Issue | Impact |
|---|---|---|
| 14 | **Orphaned nodes** in `01-master-pipeline` (`Merge Original + Hunter`) and `06-campaign-dispatcher` (`Create a row`) | Leftovers from iteration. In the dispatcher's case the orphan is the Supabase insert, so that path stores nothing. |
| 15 | **Google Sheets as a transactional store** | No constraints, no transactions, and row-number-based matching that breaks if rows are manually reordered. |
| 16 | **No test coverage of any kind** | The 99 KB of parsing and scoring logic is verified only by having been run against live data. |

### Repository-wide

| # | Issue |
|---|---|
| 17 | **Credentials were originally hardcoded** in HTTP header parameters rather than held in n8n credential objects. They have been replaced with `$env` expressions here — see [SETUP.md](SETUP.md). |
| 18 | **No CI, no linting, no schema migrations.** The Supabase schema exists only as implied by the node configurations; there are no `CREATE TABLE` statements in version control. |

---

## What I would do differently

1. **Put the tenant in the key before the second user arrives.** The debounce buffer shipped on a single literal Redis key, which quietly made the agent correct for one conversation at a time; it is now keyed on `wa_id` (Known limitations #1). The one-line fix was never the hard part — noticing that a shared buffer in a per-conversation flow is a correctness bug, not a tidiness one, was. Any state a multi-tenant flow holds between steps needs the tenant identifier in its key from the first commit.
2. **Replace substring escalation with structured output.** Have the agent return `{"answer": ..., "escalate": true}` and branch on the boolean. This removes the language-dependence bug in ADR-007 entirely.
3. **Check the schema into version control.** A `schema.sql` with the 22 tables and the two ranking views would make this repository reproducible instead of merely readable. Its absence is the biggest gap between "delivered system" and "portfolio artifact".
4. **Extract shared JavaScript.** `Locations` appears twice at 15 KB each, and the email extractor exists in three near-identical copies. n8n does not have a module system, but a single "utilities" sub-workflow, or one Code node whose functions the others import via `$getWorkflowStaticData`, would collapse most of that duplication.
5. **Test the pure functions.** Age estimation, location normalization and email extraction are deterministic string-in/string-out functions. Lifting them into a small Node package with Jest tests and pasting the built output into the Code nodes would make them verifiable — and would have caught the hardcoded year.
6. **Add a dead-letter queue for async callbacks.** A `sent_at` timestamp plus a sweeper that re-queues records older than the expected SLA closes the silent-loss hole in the Clay round-trip.
7. **Skip Sheets for anything transactional.** The progression from Sheets to Supabase across these four systems already reflects this lesson being learned. Systems 02 and 03 are markedly more robust than 04 for exactly this reason.
