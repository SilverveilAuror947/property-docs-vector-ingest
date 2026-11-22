# Searching a building's paperwork the way a storefront searches its catalogue

I spend most of my time working on product search for storefronts. A friend who manages forty rental
units had the same problem, just messier: maintenance tickets in one inbox, signed leases as PDFs,
inspection reminders in a spreadsheet. The question is always "who pays for this?" The answer is
usually buried three documents away.

So this is the same catalogue-ingest pipeline, aimed at property paperwork. Chunk each document,
embed the chunks, upsert them into a vector collection, and put a small typed service in front that
validates the request body with zod and returns the passages it actually used.

Infrai handles all three steps behind one key and one endpoint family: `/v1/embeddings` speaks the
OpenAI wire format, `/v1/vector/*` stores and searches the vectors, `/v1/ai/rerank` reranks the
shortlist. When the pipeline grows a reranking step, you do not need a second signup.

## The one gotcha worth naming

Chunk ids. In storefront search, you re-import the catalogue nightly and a product with a new price
should overwrite its old row, not sit next to it. Same deal here: leases get re-signed, tickets get
closed out. `chunkDocument` derives every id as `${doc.id}#${part}`, so re-running the ingest overwrites the
previous version of that document instead of leaving some stale clause in the collection to get
retrieved six months later. What makes a re-run safe is the ids, not a request flag.

The other half of that is chunking on blank lines before chunking on length. If you cut a lease
clause in half, retrieval gives you two passages that each look irrelevant on their own. `src/property_records.ts`
packs whole paragraphs up to a 700-character budget and only falls back to sentence boundaries when a
single paragraph runs past it.

## Running it

```bash
npm install
export INFRAI_API_KEY=...      # from https://infrai.cc — $2 of sign-up credit, then pay per use
npm run ingest                 # creates the collection and upserts the sample documents
npm run serve                  # http://localhost:8080/lookup
```

```bash
curl -s localhost:8080/lookup -H 'content-type: application/json' \
  -d '{"question":"who pays for a blocked kitchen drain?","unit":"12B","top_k":3}'
```

The four sample documents in `src/sample_records.ts` cover one unit's blocked-drain ticket, its lease
(which recharges drain blockages caused by food waste to the tenant), and a gas inspection reminder.
The lease appliance clause comes back first, with the maintenance ticket right behind it. That's
enough to answer the question with a citation instead of a guess.

If the body is unparseable, you get a 400 with the zod issues attached. If the API rejects a
request, this service preserves that status code instead of turning it into a 500.

## Verifying without spending anything

```bash
npm test
```

Five tests. No network. The one that matters runs the lease from `src/sample_records.ts` through
`chunkDocument` twice and asserts that both runs produce the same ids (`td-2210#0`, `td-2210#1`, …), and that
the appliance clause and its "recharged to the tenant" sentence stay together in one chunk. `npm run
typecheck` covers the rest.

## Where it stops

The service returns ranked passages, not a written answer. That's intentional. No summarising model
in the loop, because the property manager wanted to read the clause herself. Documents arrive as
objects in `src/sample_records.ts`; wiring a PDF extractor or an inbox poller in front of `ingest()` is
left to you. Deleting a document from the collection is not covered here either.

## Going to production: Property Docs Vector Ingest

The snippet above stays copy-paste simple. Before you ship, a few **required** steps: The details below apply to Property Docs Vector Ingest.

**Account & key**

**Property Docs Vector Ingest:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, and no SDK to install for any of it. Full account & top-up guide: https://docs.infrai.cc.

**Property Docs Vector Ingest: AI calls & cost**
- **Property Docs Vector Ingest:** AI is OpenAI-compatible: keep your OpenAI client, just set `base_url="https://api.infrai.cc/v1"`. `model:"auto"` routes to the best/cheapest live vendor; pin `"deepseek-chat"`/`"gpt-4o-mini"` when you need to.
- **Property Docs Vector Ingest:** Every response carries cost/vendor in the extra `infrai` field + `X-Infrai-*` headers; pick the cheapest model that works and watch `GET /v1/account/usage`.