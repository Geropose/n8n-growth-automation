# n8n Growth Automation

A retrieval-augmented WhatsApp agent that answers health-insurance policy questions from uploaded PDFs, grounded strictly in the retrieved text and escalating to a human when it is out of scope — it ran in production against real users. Alongside it, three growth-automation systems delivered to freelance clients: a LinkedIn relationship-graph scorer and two multi-stage lead enrichment pipelines that turn raw scraped contacts into deduplicated, verified, scored records.

![License](https://img.shields.io/badge/license-MIT-blue)
![Platform](https://img.shields.io/badge/platform-n8n-EA4B71)
![Language](https://img.shields.io/badge/logic-JavaScript-f7df1e)
![Status](https://img.shields.io/badge/status-delivered-success)

---

## Overview

**System 01 is the piece to read first.** It is a conversational agent over WhatsApp: an operator uploads policy PDFs, an asynchronous OCR pipeline parses and chunks them into a Pinecone vector store, and a retrieval-augmented agent answers inbound member questions in the user's own language. The system prompt, not a filter downstream, is the safety layer — it forbids answering outside the retrieved context, requires that a retrieved chunk actually address the question rather than merely share keywords, demands exact figures for anything cost-related, and prohibits medical advice outright. Questions it cannot ground are escalated to a human operator through Chatwoot. Inbound messages are buffered in Redis for ten seconds so that a burst of short messages becomes one coherent turn instead of several disjointed answers. It ran in production against real users.

The other three systems are growth pipelines, built for three different freelance clients. Outbound teams lose most of their time on the same three problems: the contact data they buy or scrape is dirty, the enrichment services they depend on are rate-limited and expensive, and the qualification rules that decide who is worth contacting live in someone's head instead of in code. Each pipeline attacks those three, backed by either Supabase or Google Sheets as the system of record.

The four systems share a design philosophy rather than a codebase. Every pipeline is idempotent and resumable: work is claimed from a queue, processed in small batches with deliberate delays between external calls, and marked as processed in the source table so a crash or a rate-limit never reprocesses the same record. Expensive third-party results are persisted to a durable store the moment they arrive, before any transformation happens, so a downstream bug never costs API credits twice. Qualification logic that would normally be a spreadsheet filter is instead written as explicit, testable JavaScript — roughly 99 KB of it across 21 Code nodes, covering age estimation from LinkedIn history, ISO-3166 location normalization, email extraction with domain allowlisting, and a multi-factor profile scoring model.

All four run on n8n, which is the orchestration platform rather than the subject; see [Tech Stack](#tech-stack) for what that choice bought and what it cost.

> **Client work, anonymized.** All four systems were delivered as freelance engagements. Client names, real credentials, document IDs, and scraped personal data have been replaced with placeholders. See [docs/SETUP.md](docs/SETUP.md) for how to supply your own.

> **Curated republication.** The workflows were built and run on live n8n instances, then exported here; the JavaScript, documentation, and anonymization were assembled for publication. The commit history therefore begins at publication rather than at development.

---

## Key Features

- **Retrieval-grounded conversational agent.** Async OCR ingestion (LlamaParse) → token-based chunking → Gemini embeddings → Pinecone, exposed to a LangChain agent as a retrieval tool with a system prompt that forbids answering outside retrieved context.
- **Message debouncing for chat.** Inbound WhatsApp messages are buffered in Redis and only dispatched to the LLM once the user stops typing, so rapid-fire messages become one coherent turn instead of several.
- **Resumable batch processing.** Every pipeline claims work from a queue table or sheet, processes in configurable batches, and writes a processed flag — so re-runs are safe and partial failures are cheap.
- **Credit-preserving persistence.** Scraper output is written to durable storage before filtering or transformation, so downstream logic can be re-run without repaying for the same API calls.
- **Multi-factor profile scoring.** LinkedIn profiles are scored on digital influence and career seniority, with thresholds read from a database config table rather than hardcoded.
- **Normalized relationship graph.** A LinkedIn profile fan-out writes into 7 related Supabase tables (experience, education, projects, certifications, languages, companies, interactions) with foreign keys resolved at insert time.
- **Modular sub-workflow composition.** The outbound pipeline is decomposed into a router plus independently runnable branches, invoked via `executeWorkflow` rather than duplicated inline.

---

## Architecture

```mermaid
flowchart TB
    subgraph sources["External Data Sources"]
        apify["Apify Actors<br/>LinkedIn / Apollo / Google Places"]
        clay["Clay<br/>phone + profile enrichment"]
        hunter["Hunter.io<br/>email verification"]
        firecrawl["Firecrawl<br/>site crawling"]
        meta["Meta WhatsApp<br/>Cloud API"]
    end

    subgraph n8n["n8n Orchestration Layer"]
        wa["01 · WhatsApp RAG Agent"]
        lg["02 · LinkedIn Graph Intelligence"]
        le["03 · Lead Enrichment"]
        prospect["04 · Outbound Prospecting"]
    end

    subgraph ai["AI / Retrieval"]
        llama["LlamaParse<br/>async OCR"]
        gemini["Google Gemini<br/>chat + embeddings"]
        pine["Pinecone<br/>vector store"]
        redis["Redis<br/>message buffer"]
    end

    subgraph storage["Systems of Record"]
        supa["Supabase<br/>22 tables and views"]
        sheets["Google Sheets<br/>staging and handoff"]
    end

    subgraph outputs["Activation"]
        instantly["Instantly.ai<br/>email sequences"]
        chatwoot["Chatwoot<br/>human handoff"]
    end

    meta --> wa
    llama --> pine
    wa --> llama
    wa --> redis
    wa --> gemini
    gemini --> pine
    wa --> chatwoot
    wa --> supa

    apify --> lg
    lg --> supa

    clay --> le
    le --> supa
    le --> sheets
    le --> clay

    apify --> prospect
    firecrawl --> prospect
    hunter --> prospect
    prospect --> sheets
    prospect --> instantly
```

### Components

| # | System | Responsibility | Store |
|---|--------|----------------|-------|
| **01** | [WhatsApp RAG Agent](workflows/01-whatsapp-rag-agent/) | Ingest PDFs into a vector store; answer inbound WhatsApp questions grounded in retrieved text; escalate to a human when out of scope | Pinecone + Supabase + Redis |
| **02** | [LinkedIn Graph Intelligence](workflows/02-linkedin-graph-intelligence/) | Scrape a profile's posts and reactors, rank the people who engage most, then deep-enrich those profiles into a normalized graph and score them | Supabase |
| **03** | [Lead Enrichment](workflows/03-lead-enrichment-clay-supabase/) | Ingest Clay exports, score and filter leads, round-trip them through Clay for phone discovery via webhooks, write results back | Supabase + Sheets |
| **04** | [Outbound Prospecting](workflows/04-outbound-prospecting/) | Scrape institutions and decision-makers, verify emails, crawl sites for missing contacts, push qualified leads into email sequences | Google Sheets |

Each folder has its own README describing that system's flows in detail. The deep architectural treatment — data flows, decision records, and known limitations — is in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

---

## Tech Stack

| Technology | Used for | Why | Authorship |
|---|---|---|---|
| **n8n** | Workflow orchestration, scheduling, retries | Self-hostable, gives a visual execution trace per node — decisive for debugging long scrape pipelines where failures are data-dependent | Third-party platform |
| **JavaScript (Code nodes)** | Scoring, normalization, parsing, extraction | ~99 KB of business logic that would be unreadable as chained no-code nodes | **Original** |
| **Supabase (Postgres)** | System of record for graph and lead data | Relational integrity for a 22-table normalized schema; SQL views push ranking logic into the database | **Original schema design** |
| **Google Sheets** | Staging, client-facing handoff, cheap durable cache | Clients could inspect and correct data without a login; also the integration surface Clay expected | Third-party service |
| **Apify** | LinkedIn, Apollo and Google Places scraping | Managed proxies and actor maintenance; avoided owning anti-bot infrastructure | Third-party actors |
| **Clay** | Phone number and profile enrichment | Waterfall enrichment across many providers behind one webhook | Third-party service |
| **Hunter.io** | Email deliverability verification | Bounce protection before sequences; `deliverable`/`accept_all`/`valid` used as the accept gate | Third-party service |
| **Firecrawl** | Site mapping and content extraction | Handled JS-rendered pages the plain HTTP crawler could not | Third-party service |
| **Pinecone** | Vector store for document retrieval | Managed ANN index; n8n has a first-class retrieval-tool node | Third-party service |
| **Google Gemini** | Chat model and embeddings | Single provider for both, strong multilingual behaviour for the Spanish/English mix | Third-party model |
| **LlamaParse** | OCR / PDF-to-text | Handled scanned policy documents that plain text extraction failed on; async job + polling | Third-party service |
| **Redis** | Inbound message buffering | List push/read/delete gives a debounce window with no extra infrastructure | Third-party service |
| **Chatwoot** | Human agent handoff | Client already ran support there; kept escalation in their existing inbox | Third-party service |
| **Instantly.ai** | Cold email sequencing | Client's existing sending infrastructure | Third-party service |

**What is mine:** the workflow topologies, the Supabase schema, all JavaScript in Code nodes, the agent system prompt, and the batching/idempotency patterns. **What is not:** the n8n platform, the community nodes, the Apify actors, and every hosted API above. No third-party source code is vendored into this repository.

---

## Getting Started

**Prerequisites:** an n8n instance (self-hosted or cloud), and accounts for whichever services a given workflow touches.

```bash
git clone https://github.com/<your-username>/n8n-growth-automation.git
cd n8n-growth-automation
cp .env.example .env
```

Fill in `.env`, then set the environment variables on your n8n instance and allow expression access to them:

```bash
export N8N_BLOCK_ENV_ACCESS_IN_NODE=false
```

Import a workflow through the n8n UI — **Workflows → Import from File** — and pick any JSON under `workflows/`. After importing you must:

1. **Reconnect credentials.** Credential references are exported by ID; n8n will show them as missing. Create your own and re-select them on each node.
2. **Replace placeholder IDs.** Every `GOOGLE_SHEET_ID_*`, `CLAY_SOURCE_ID`, `META_PHONE_NUMBER_ID`, `APOLLO_SEQUENCE_ID` and `INSTANTLY_CAMPAIGN_ID` is a placeholder standing in for a real resource.
3. **Create the Supabase schema.** Systems 02 and 03 expect tables that are not shipped here — the expected shape is documented in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).
4. **Start with a manual trigger.** Most workflows have both a schedule and a manual trigger; run manually with a small `Limit` value before enabling any schedule.

Full instructions, including how to obtain each API key, are in [docs/SETUP.md](docs/SETUP.md).

---

## Project Structure

```
.
├── workflows/
│   ├── 01-whatsapp-rag-agent/          # Conversational RAG over WhatsApp (37 nodes)
│   │   └── whatsapp-rag-agent.json     #   ingestion + retrieval + human escalation
│   │
│   ├── 02-linkedin-graph-intelligence/ # Engagement graph + profile scoring (66 nodes)
│   │   ├── 01-profile-scoring-orchestrator.json   # parent flow: rank and score
│   │   ├── 02-interactor-profile-enrichment.json  # child flow: 7-table fan-out
│   │   └── 03-post-scraper.json                   # event-scoped post collection
│   │
│   ├── 03-lead-enrichment-clay-supabase/  # Clay round-trip enrichment (62 nodes)
│   │   ├── 01-lead-ingest-age-scoring.json      # age estimation from LinkedIn history
│   │   ├── 02-lead-ingest-segment-scoring.json  # surname-based segment classifier
│   │   ├── 03-phone-enrichment-clay.json        # outbound to Clay, inbound webhook
│   │   ├── 04-phone-sync-sheets-supabase.json   # scheduled Sheets ↔ Supabase sync
│   │   ├── 05-batch-queue-manager.json          # monthly 300-record batching
│   │   └── 06-campaign-dispatcher.json          # campaign-driven keyword dispatch
│   │
│   └── 04-outbound-prospecting/        # Scrape → verify → sequence (104 nodes)
│       ├── 01-master-pipeline.json     # end-to-end flow
│       ├── 02-apollo-scraper.json      # sub-workflow: Apollo extraction
│       ├── 03-validation-router.json   # sub-workflow: branch on email presence
│       ├── 04-validation-with-email.json
│       ├── 05-validation-without-email.json
│       └── 06-firecrawl-contact-extractor.json
│
├── docs/
│   ├── ARCHITECTURE.md                 # data flows, ADRs, known limitations
│   └── SETUP.md                        # prerequisites, env vars, per-service keys
│
├── .env.example
└── LICENSE
```

`_archive/` holds earlier iterations, abandoned experiments and third-party templates. It is git-ignored and intentionally not part of the published repository.

---

## License

[MIT](LICENSE).

The workflow definitions, JavaScript logic, database schema and prompts are original work. The n8n platform, community nodes, Apify actors and all hosted APIs referenced here belong to their respective owners and are used as external services — none of their source code is included in this repository.
