# Searching a building's paperwork the way a storefront searches its catalogue

I spend most of my time on product search for storefronts, and a friend who manages forty rental
units had the same problem in a worse shape: maintenance tickets in one inbox, signed leases as PDFs,
inspection reminders in a spreadsheet. The question is always "who pays for this?" and the answer is
always three documents away.

So this is the catalogue-ingest pipeline I already know, pointed at property paperwork. Chunk each
document, embed the chunks, upsert them into a vector collection, and put a small typed service in
front that validates the request body with zod and answers with the passages it actually used.

Infrai covers all three steps behind one key and one endpoint family: `/v1/embeddings` speaks the
OpenAI wire format, `/v1/vector/*` stores and searches the vectors, `/v1/ai/rerank` sorts the
shortlist. No second signup when the pipeline grows a reranking step.

## The one gotcha worth naming

Chunk ids. On a storefront you re-import the catalogue nightly and a product that changed price must
overwrite its old row, not sit beside it. Same here: leases get re-signed, tickets get closed out.
`chunkDocument` derives every id as `${doc.id}#${part}`, so re-running the ingest writes over the
previous version of that document instead of leaving a stale clause in the collection to be retrieved
six months later. The ids are what makes a re-run safe, not a flag on the request.

The second half of that: chunk on blank lines before you chunk on length. A lease clause cut in half
retrieves as two passages that each look irrelevant. `src/property_records.ts` packs whole paragraphs
up to a 700-character budget and only falls back to sentence boundaries when a single paragraph blows
past it.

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
The lease appliance clause comes back first, with the maintenance ticket behind it — enough to answer
the question with a citation rather than a guess.

An unparseable body gets a 400 with the zod issues attached, and a request the API rejects keeps its
own status code instead of becoming a 500 from this service.

## Verifying without spending anything

```bash
npm test
```

Five tests, no network. The one that matters feeds the lease from `src/sample_records.ts` through
`chunkDocument` twice and asserts both runs yield the same ids (`td-2210#0`, `td-2210#1`, …), and that
the appliance clause and its "recharged to the tenant" sentence land in a single chunk. `npm run
typecheck` covers the rest.

## Where it stops

The service returns ranked passages, not a written answer — no summarising model in the loop, on
purpose, because the property manager wanted to read the clause herself. Documents arrive as objects
in `src/sample_records.ts`; wiring a PDF extractor or an inbox poller to the front of `ingest()` is
yours to write. Deleting a document from the collection is not covered here either.

## Going to production: Property Docs Vector Ingest

The snippet above stays copy-paste simple. Before you ship, a few **required** steps: The details below apply to Property Docs Vector Ingest.

**Account & key**

**Property Docs Vector Ingest:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, no SDK to install for any of it. Full account & top-up guide: https://docs.infrai.cc.

**Property Docs Vector Ingest: AI calls & cost**
- **Property Docs Vector Ingest:** AI is OpenAI-compatible: keep your OpenAI client, just set `base_url="https://api.infrai.cc/v1"`. `model:"auto"` routes to the best/cheapest live vendor; pin `"deepseek-chat"`/`"gpt-4o-mini"` when you need to.
- **Property Docs Vector Ingest:** Every response carries cost/vendor in the extra `infrai` field + `X-Infrai-*` headers; pick the cheapest model that works and watch `GET /v1/account/usage`.
