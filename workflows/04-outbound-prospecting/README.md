# 04 · Outbound Prospecting

End-to-end pipeline from a list of cities to leads loaded into an email sequence, targeting higher-education institutions. The earliest of the four systems, and the least tidy — it contains orphaned nodes from iteration and uses Google Sheets where later systems use Postgres.

**6 workflows · 104 nodes · ~27 KB of JavaScript**

| File | Nodes | Role |
|---|---|---|
| `01-master-pipeline.json` | 54 | End-to-end flow |
| `02-apollo-scraper.json` | 8 | Sub-workflow: Apollo extraction |
| `03-validation-router.json` | 5 | Sub-workflow: branch on email presence |
| `04-validation-with-email.json` | 12 | Sub-workflow: Hunter.io verification branch |
| `05-validation-without-email.json` | 14 | Sub-workflow: site-crawling discovery branch |
| `06-firecrawl-contact-extractor.json` | 11 | Alternative extractor using Firecrawl |

## Flow

1. Read target cities from a sheet, loop one at a time.
2. Scrape institutions via Apify Google Places, then decision-makers via Apollo.
3. **Persist raw output before filtering.** Scraper results go to a sheet untouched; transformation reads from there. Apify charges per result, so iterating on filter logic must never re-trigger a scrape.
4. Filter titles matching `University`, `College` or `Institute` — the same kind of institution is named three different ways, and a single keyword silently drops a third of the market.
5. Branch on whether the contact already has an email.
6. Verify with Hunter.io. Accepted: `deliverable`, `accept_all`, `valid`. Everything else is written to a rejects sheet rather than discarded, so the reject rate stays measurable.
7. Push accepted leads into Instantly.ai sequences.

## Contact discovery for missing emails

`Code - Planner` generates up to 40 candidate URLs per domain by combining the origin with 28 conventional contact paths (`/contact`, `/about`, `/directory`, `/faculty`, `/admissions/contact`, …) across both `www` and apex variants. Each is fetched and parsed.

The extractor (`Code`, 190 lines) does more than run a regex over the HTML. It:

- decodes HTML entities including the `&commat;` / `&period;` obfuscation used to defeat naive scrapers;
- infers which domains legitimately belong to the site — from the base URL, from emails already found, and from the most frequent absolute-link hostnames — and filters candidates against that allowlist;
- resolves base domains with compound-ccTLD awareness, so `cs.ox.ac.uk` reduces to `ox.ac.uk` rather than `ac.uk`.

Without the allowlist, a university contact page yields the CMS vendor, the accessibility consultant, and three footer suppliers alongside the address you actually wanted.

`06-firecrawl-contact-extractor` targets the same goal through Firecrawl's map and scrape operations instead of the hand-rolled path planner, with randomized 5–7 second delays between requests.

## Why sub-workflows

The master pipeline reached 54 nodes on a single canvas and email validation had two substantially different branches. Splitting the branches into independently runnable sub-workflows called via `executeWorkflow` means each can be executed and debugged in isolation with pinned data — which matters when one branch fires up to 40 HTTP requests per record. The cost is that n8n's execution view no longer shows the whole run as one trace.

## Known issues

- **#14** — orphaned nodes in `01-master-pipeline` (`Merge Original + Hunter`) left over from iteration.
- **#15** — Google Sheets as a transactional store: no constraints, no transactions, and row-number matching that breaks if rows are reordered by hand.

See also [ADR-001](../../docs/ARCHITECTURE.md#adr-001--persist-raw-scraper-output-before-transformation), [ADR-002](../../docs/ARCHITECTURE.md#adr-002--merge-scraper-output-with-verification-results-instead-of-chaining) and [ADR-003](../../docs/ARCHITECTURE.md#adr-003--split-the-crawler-into-a-separate-flow-with-its-own-storage), all of which originate in this system.

## Import order

Sub-workflows must exist before the parents that call them:

```
02-apollo-scraper, 04-validation-with-email, 05-validation-without-email
  → 03-validation-router
    → 01-master-pipeline
```

## Dependencies

Google Sheets · Apify · Hunter.io · Firecrawl · Instantly.ai
