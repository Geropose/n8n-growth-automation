# Setup

These workflows were exported from live n8n instances. Importing one gives you the topology and the logic, but **not** a running system: credentials, external resource IDs and the database schema all have to be supplied. This document covers what you need and in what order.

Read it end to end before importing — some steps are much easier before you start wiring nodes than after.

---

## 1 · Prerequisites

| Requirement | Notes |
|---|---|
| **n8n** ≥ 1.40 | Self-hosted or cloud. The workflows use LangChain nodes (`@n8n/n8n-nodes-langchain`), which ship with recent versions. |
| **Community nodes** | Install from **Settings → Community Nodes**: `@apify/n8n-nodes-apify`, `@mendable/n8n-nodes-firecrawl`, `n8n-nodes-chatwoot`. Without these, affected workflows import with unrecognized nodes. |
| **Supabase project** | Required for systems 02 and 03. See [§4](#4--database-schema). |
| **Redis** | Required for system 01 only. Any Redis reachable from n8n. |
| **Google account** | For Sheets OAuth. Required by systems 03 and 04. |

Not every workflow needs every service. The dependency matrix is in [§6](#6--what-each-system-needs).

---

## 2 · Environment variables

```bash
cp .env.example .env
```

Fill in the values, then make them visible to the n8n **process** — not just your shell. How depends on how you run n8n:

<details>
<summary><b>Docker Compose</b></summary>

```yaml
services:
  n8n:
    image: n8nio/n8n
    env_file: .env
    environment:
      - N8N_BLOCK_ENV_ACCESS_IN_NODE=false
```
</details>

<details>
<summary><b>systemd</b></summary>

```ini
[Service]
EnvironmentFile=/path/to/.env
Environment="N8N_BLOCK_ENV_ACCESS_IN_NODE=false"
```
</details>

<details>
<summary><b>npm / local</b></summary>

```bash
set -a && source .env && set +a
n8n start
```
</details>

> **`N8N_BLOCK_ENV_ACCESS_IN_NODE=false` is mandatory.** n8n blocks `$env` access inside nodes by default. Without it, every `{{ $env.APIFY_API_TOKEN }}` expression resolves to an empty string and the corresponding HTTP calls return 401 with no obvious cause.
>
> Note that this flag makes *all* environment variables readable from *any* Code or expression node on that instance. On a shared instance, prefer n8n credential objects (§3) over `$env` and edit those nodes accordingly.

### Obtaining each key

| Variable | Where | Cost |
|---|---|---|
| `APIFY_API_TOKEN` | [console.apify.com](https://console.apify.com) → Settings → Integrations | Free tier available; actors are pay-per-result |
| `FIRECRAWL_API_KEY` | [firecrawl.dev](https://firecrawl.dev) → Dashboard → API Keys | Free tier available |
| `HUNTER_API_KEY` | [hunter.io](https://hunter.io) → Dashboard → API | Free tier: 25 verifications/month |
| `INSTANTLY_API_KEY` | app.instantly.ai → Settings → Integrations → API | Paid |
| `LLAMA_CLOUD_API_KEY` | [cloud.llamaindex.ai](https://cloud.llamaindex.ai) → API Keys | Free tier: 1000 pages/day |

---

## 3 · Credentials to create in n8n

Credential references are exported by internal ID. After import, n8n shows them as missing on each node — this is expected. Create your own under **Credentials → New**, then reopen each affected node and select it.

| Credential type | Used by | How to obtain |
|---|---|---|
| **Supabase API** | 01, 02, 03 | Supabase → Project Settings → API. Use the host URL and the `service_role` key. |
| **Google Sheets OAuth2** | 03, 04 | Google Cloud Console → enable Sheets + Drive APIs → OAuth client (Web application) → add n8n's OAuth redirect URL. |
| **Apify API** | 02 | Same token as `APIFY_API_TOKEN`. |
| **Firecrawl API** | 04 | Same key as `FIRECRAWL_API_KEY`. |
| **Google Gemini (PaLM) API** | 01 | [aistudio.google.com](https://aistudio.google.com) → Get API key. |
| **Pinecone API** | 01 | Pinecone console → API Keys. |
| **Redis** | 01 | Host, port and password for your Redis instance. |
| **Chatwoot** | 01 | Chatwoot → Profile Settings → Access Token. Base URL is `https://app.chatwoot.com` unless self-hosted. |
| **WhatsApp (Meta)** | 01 | See [§5](#5--whatsapp-specific-setup). |

**Recommended:** move the `$env` expressions into credential objects as you go. Header-based auth via `$env` is how the original was written; n8n credentials are the better practice and are why they exist.

---

## 4 · Database schema

**The Supabase schema is not included in this repository.** It existed only in the hosted projects, and there are no migrations to ship. You will need to create the tables before systems 02 and 03 will run.

The expected shape is fully recoverable from the workflow JSON — every Supabase node lists its `tableId` and the exact `fieldId` values it writes. To reconstruct a table, open the corresponding node in the n8n editor and read the field mapping.

Tables and views referenced across the repository:

**System 02 — LinkedIn graph**
```
profiles                          personas
companies                         experiences
interactuadores                   languages
interactuadores_experiences       linkedin_posts
interactuadores_education         linkedin_interacciones
interactuadores_projects          ranking_personas_cercanas
interactuadores_certifications    event_participants
                                  event_linkedin_posts
```

**System 03 — Lead enrichment**
```
leads          florida_leads          leadsclay          campaigns
```

**Views** (must be created as SQL views, not tables)
```
vista_ranking_personas_cercanas   — aggregates linkedin_interacciones per actor;
                                    must expose profile_id, perfil_principal, perfil_url,
                                    actor_linkedin_id, actor_name, actor_linkedin_url,
                                    actor_position, actor_picture_url, total_interacciones,
                                    posts_interactuados

v_leads_need_phone                — leads awaiting phone enrichment;
                                    must expose id, full_name, job_title, linkedin_profile,
                                    company_name, phone_searched, estimated_age
```

System 02 also expects a **configuration table** with `clave` / `valor` columns, holding at minimum:

| `clave` | `valor` | Meaning |
|---|---|---|
| `min_seguidores_linkedin` | e.g. `1000` | Minimum LinkedIn followers to qualify |
| `min_seguidores_instagram` | e.g. `1000` | Minimum Instagram followers to qualify |

If these rows are absent the scoring node falls back to `1000` for both.

---

## 5 · WhatsApp-specific setup

System 01 needs a Meta app with WhatsApp Business, which is the most involved part of the whole repository.

1. Create an app at [developers.facebook.com](https://developers.facebook.com) and add the **WhatsApp** product.
2. Copy the **Phone number ID** from the WhatsApp → API Setup panel and replace every `META_PHONE_NUMBER_ID` placeholder in the workflow.
3. **Verification webhook.** The workflow contains two webhook nodes sharing one path — a GET that echoes `hub.challenge` for Meta's handshake, and a POST that receives messages. Activate the workflow, copy the **production** URL of the GET webhook, and register it in Meta → WhatsApp → Configuration → Callback URL, with a verify token of your choosing.
4. Subscribe to the `messages` webhook field.
5. **Pinecone index.** Create an index named `whatsapp-rag` whose dimensions match your Gemini embedding model (`text-embedding-004` → 768). A dimension mismatch fails at insert time with an opaque error.
6. **Chatwoot.** Create an inbox; the workflow creates contacts and conversations through the API.
7. **Ingest a document** through the form trigger before testing chat. With an empty index the retrieval tool returns nothing and the agent will correctly refuse to answer everything.

> Before running this workflow, read the [Known limitations](ARCHITECTURE.md#known-limitations) section. Defect #1 (the hardcoded Redis key) is resolved, but the export is still missing two `main` connections in the conversation path — you will need to fix at least defects #2 and #3 before the workflow will run at all.

---

## 6 · What each system needs

| | Supabase | Sheets | Redis | Pinecone | Gemini | Apify | Clay | Hunter | Firecrawl | Instantly | Chatwoot | Meta |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **01** WhatsApp RAG | ● | | ● | ● | ● | | | | | | ● | ● |
| **02** LinkedIn Graph | ● | | | | | ● | | | | | | |
| **03** Lead Enrichment | ● | ● | | | | | ● | | | | | |
| **04** Outbound | | ● | | | | ● | | ● | ● | ● | | |

---

## 7 · Importing and first run

1. **Workflows → Import from File**, select a JSON from `workflows/`.
2. Reconnect credentials on every node showing a warning.
3. Find and replace the placeholder IDs. Search the canvas for `GOOGLE_SHEET_ID_`, `CLAY_SOURCE_ID`, `META_PHONE_NUMBER_ID`, `INSTANTLY_CAMPAIGN_ID`, `APOLLO_SEQUENCE_ID`.
4. **Lower every `Limit` node before the first run.** Set them to 1–5. Note that several `Limit` nodes have names that do not match their configured values (documented as defect #12) — trust the value, not the name.
5. **Run manually.** Every workflow has a manual trigger alongside its schedule. Use it.
6. **Only then enable the schedule.** Several workflows run monthly; an accidental activation with production limits can consume a month of API credits in one pass.

### Import order for multi-workflow systems

Sub-workflows must exist before the parents that call them, because `executeWorkflow` nodes reference workflow IDs that you will need to re-select after import.

- **System 02:** `02-interactor-profile-enrichment` → `01-profile-scoring-orchestrator` → `03-post-scraper`
- **System 04:** `02-apollo-scraper`, `04-validation-with-email`, `05-validation-without-email` → `03-validation-router` → `01-master-pipeline`

---

## 8 · Tests

There are none. The JavaScript in the Code nodes is verified only by having been run against live data — this is a known gap, discussed in [ARCHITECTURE.md](ARCHITECTURE.md#what-i-would-do-differently).

To exercise a workflow without hitting paid APIs, use n8n's **pin data** feature: run a node once, pin its output, and subsequent runs replay the pinned data instead of calling the provider. Two curated workflows ship with pinned sample data already (anonymized) — `02-interactor-profile-enrichment` and `01-profile-scoring-orchestrator`.

---

## 9 · A note on the redacted values

Every credential in this repository was replaced with a placeholder or an `$env` expression before publication. The original values were live keys belonging to the author's client projects; they are not recoverable from this repository or its history, and none of them will work.

If you are the author restoring these workflows: the mapping from placeholder to original resource is not stored here by design. Retrieve real values from the corresponding provider consoles.
