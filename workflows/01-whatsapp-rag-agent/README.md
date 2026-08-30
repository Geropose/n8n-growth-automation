# 01 · WhatsApp RAG Agent

> **This export is incomplete and will not run as imported.** Two `main` connections are missing from the exported `connections` object, at opposite ends of the conversation path, so importing `whatsapp-rag-agent.json` into n8n produces a workflow whose inbound branch never fires.
>
> - **`Respond` → `is Message?` is missing.** The POST webhook declares an output port with zero targets (`"Respond": { "main": [ [] ] }`), so nothing downstream of the trigger executes, and the ten expressions across the flow that read `$('Respond')` cannot resolve. This edge *is* inferable with confidence — payload shape, canvas adjacency, and the "Paso 5" sticky note all agree — but it has deliberately been left unwired, because restoring it alone would make the file look complete while the reply path stayed severed.
> - **The parent of the escalation `If` cannot be determined from the file.** Canvas position points to `Respuesta Final`; the data shape points to `AI Agent1`. They are not interchangeable: `Respuesta Final` is a `Set` v3.4 without `includeOtherFields`, so it emits only `{response}` and drops `output` — the field both `If` and `Send` read. Wiring the visually obvious edge yields a flow that looks correct, never escalates, and sends empty replies.
>
> Reconstructing either edge is a judgement call about the author's intent that this file does not settle, so neither has been guessed. Anyone importing this should reconnect against the deployed behaviour, not against the canvas layout. Full detail in [Known limitations #3](../../docs/ARCHITECTURE.md#known-limitations).

A conversational agent that answers health-insurance policy questions over WhatsApp, grounded strictly in PDF documents uploaded by an operator.

**1 workflow · 37 nodes · ran in production with real users**

| File | Nodes | Purpose |
|---|---|---|
| `whatsapp-rag-agent.json` | 37 | Document ingestion, retrieval, conversation, human escalation |

## What it does

Two independent paths share one canvas.

**Ingestion.** An operator uploads a PDF through an n8n form. The file goes to LlamaParse for OCR; because parsing is asynchronous, the workflow polls the job status every 3 seconds until it reports `SUCCESS`, then fetches the text. That text is split into 300-token chunks with 30-token overlap, embedded with Gemini, and inserted into a Pinecone index named `whatsapp-rag`.

**Conversation.** Meta's Cloud API posts inbound messages to a webhook. The flow discards delivery-status callbacks, resolves the sender against a Supabase `contacts` table (creating the contact in both Supabase and Chatwoot on first contact, and linking the two by conversation ID), then buffers the message in Redis for 10 seconds so a burst of short messages becomes a single turn. The assembled prompt goes to a LangChain conversational agent on Gemini with the Pinecone index attached as a retrieval tool. If the reply signals that a human is needed, the flow branches to escalation instead of replying.

## Design notes

- **The system prompt is the safety layer.** It forbids answering outside retrieved context, requires verifying that a retrieved chunk actually addresses the question rather than merely sharing keywords, demands exact figures for anything cost-related, and prohibits medical advice outright. It also instructs the model to mirror the user's language.
- **Debouncing is what makes it feel human.** Without it, four rapid messages produce four disjointed answers and four inference calls.
- **Chatwoot is the escalation target** because the client already ran support there; handoff lands in the inbox their agents already watch.

## Before you run this

Read [Known limitations](../../docs/ARCHITECTURE.md#known-limitations) first. Seven defects are documented for this workflow. Two still matter before any real deployment:

- **#1** — **RESOLVED.** The Redis key was the literal `testuser123` in all three Redis nodes, so the debounce buffer was shared across all users rather than scoped per conversation. All three nodes now key on `=debounce:{{ $('Respond').item.json.body.entry[0].changes[0].value.contacts[0].wa_id }}`, scoping the buffer to the sender's WhatsApp ID.
- **#2** — `Contacto Nuevo?` references a node name that does not exist (`Buscar Contacto en DB` vs the actual `Buscar contacto en BD`).
- **#3** — the export is missing two `main` connections, so the conversation path does not execute on import. See the warning at the top of this file.

Setup instructions, including the Meta app configuration, are in [SETUP.md §5](../../docs/SETUP.md#5--whatsapp-specific-setup).

## Dependencies

Supabase · Redis · Pinecone · Google Gemini · LlamaParse · Chatwoot · Meta WhatsApp Cloud API
