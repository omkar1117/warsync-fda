# WarnSync MCP

A reference implementation of the **serving layer** from *WarnSync: An
Asynchronously Synchronized Model Context Protocol Server for FDA
Warning-Letter Intelligence* — an MCP server that keeps a stable tool surface
over a document corpus that keeps changing underneath it.

The problem it addresses: most RAG systems index once and serve forever. For a
regulatory enforcement corpus that is wrong in a way that matters — new letters
are posted continuously, old ones are revised and occasionally withdrawn, and an
agent answering from a stale index is not merely unhelpful but misleading. The
answer here is not to retrain anything. The model stays frozen; the corpus is
versioned; every retrieved chunk carries the letter version and ingestion
timestamp that produced it; and clients learn the corpus moved through the
protocol itself rather than by polling or convention.

```
$ python scripts/demo_live.py

5. A new letter appears upstream
  dropped WL-2026-0224.json into the watched corpus at 18:31:14
  (the server is polling; nothing was told to it directly)

6. Waiting for the protocol-native notification...
  + 1.95s  ResourceUpdated  uri=warnsync://manifest
  + 1.95s  ResourcesListChanged

7. Refetching what changed (notify-then-fetch)
  NEW      WL-2026-0224 v1 at 2026-08-31T23:31:33Z

8. The same query, after the commit
  WL-2026-0224 v1 c0 (0.445) — Stonebrook Biologics, Inc.
```

## What it looks like in a client

The screenshots below are from a separate dashboard over the real FDA
warning-letter listing. **The dashboard is not part of this repository**:
this repo ships the server, and the dashboard shows the kind of interface an
agent or analyst would build over it. Every letter shown is real, public FDA
correspondence. None of it comes from the synthetic sample corpus.

**Overview.** Shows when the corpus was last synced, takes free-text questions,
filters by date range and issuing office, and places each letter as a square on
its issue date, coloured by violation type.

![Dashboard overview: sync date, question box, date and office filters, and a dot timeline of letters by issue date coloured by violation type](docs/images/dashboard-overview.png)

**Letter list.** The letters in the current range, newest first, with company,
issue date, issuing office, country and subject. A second letter to the same firm
is flagged *Repeat*.

![Table of warning letters with company, issue date, issuing office, country and subject](docs/images/dashboard-letters.png)

**Digest.** Each letter summarised in its own words: what FDA found, and what
the recipient must do next. Letters issued together under the same subject are
grouped into one entry.

![Digest of recent warning letters, one expanded to show the finding and the required response](docs/images/dashboard-digest.png)

## Scope — what this repository is and is not

**Included:** the versioned store, the change-detection and ingestion logic, the
MCP server, and a synthetic corpus that makes all of it runnable offline —
without installing anything beyond the MCP SDK.

Also included, behind the optional `eval` and `live` extras:

- **A real embedder.** `SentenceTransformerEmbedder` (all-MiniLM-L6-v2, 384-dim)
  alongside the dependency-free `HashingEmbedder`, which stays because it is
  deterministic across machines and keeps the test suite offline and fast.
- **Real vector indexes.** FAISS `IndexFlatIP` (exact) and `IndexHNSWFlat`
  (approximate) behind one interface, plus a pure-Python exact scan kept as the
  oracle the other two are scored against.
- **The live FDA poller.** Listing retrieval, letter-body extraction, citation
  and metadata extraction, issuing-office canonicalization, and an on-disk cache,
  with FDA's published 30-second crawl delay enforced in the client.
- **The evaluation harness.** Ingestion efficiency, availability under load,
  time to queryable, incremental-vs-rebuild equivalence, and retrieval quality
  against a labelled query set.

**Still not included:** OCR for scanned PDFs — letters distributed only as a
scanned PDF are detected and skipped rather than ingested, because none appeared
in the sampled corpus — and the learned metadata extractor, where the shipped
`RegexMetadataExtractor` covers cited provisions and leaves recipient and office
to the listing, which already publishes them.

The seams are explicit, not vestigial. Everything swappable sits behind a
protocol — `CorpusSource`, `Embedder`, `MetadataExtractor`, `ChunkIndex` — each
with a working default, so what is published is a complete, testable system
rather than a sketch with holes in it.

## Install and run

Requires Python 3.10+. The core runtime dependency is the MCP SDK — chunking,
the placeholder embedder, the store and retrieval are standard library, so the
tests and demos run with no model download and no network access.

```bash
python3 -m venv .venv && source .venv/bin/activate

pip install -e ".[dev]"        # or: pip install -r requirements-dev.txt

python scripts/demo.py        # in-process walkthrough; prints every tool payload
python scripts/demo_live.py   # spawns the server, subscribes, watches a change land
pytest                        # includes 4 tests over a real stdio connection

python -m warnsync_mcp --corpus data/sample_corpus --poll-interval 30
```

The evaluation and the live poller need heavier dependencies, kept out of the
core install so that neither the tests nor a plain server run depend on them:

```bash
pip install -e ".[dev,eval,live]"   # sentence-transformers, faiss-cpu, psutil, lxml
python scripts/fix_openmp.py --apply   # macOS only; see below
```

**macOS: deduplicate OpenMP before running anything that uses both.** `torch`,
`faiss-cpu` and `scikit-learn` each bundle their own `libomp.dylib`, and
importing two of them into one process aborts with *"OMP: Error #15 …
already initialized"* — which is exactly the combination the evaluation needs,
since a neural embedder feeds a FAISS index. FAISS suggests
`KMP_DUPLICATE_LIB_OK=TRUE`; **do not use it here.** Its own error text warns it
"may cause crashes or silently produce incorrect results", and a silently wrong
similarity score is indistinguishable from a real one.
`scripts/fix_openmp.py` instead points every copy at one runtime, and
`tests/test_index.py` verifies the result numerically against the exact
pure-Python oracle rather than trusting it. Re-run it after any `pip install`
that reinstalls those packages.

### Fetching the real corpus

```bash
python scripts/fetch_corpus.py --listing-only     # 4 requests, no letter bodies
python scripts/fetch_corpus.py --target 3000      # resumable; re-run to continue
```

One letter body is one HTTP request and FDA publishes `Crawl-delay: 30`, so a
3000-letter corpus is roughly 25 hours of mostly waiting. The crawl is therefore
a separate resumable script rather than something the harness does: it writes to
`data/fda_cache/` one letter at a time, skips what is already on disk, and every
experiment afterwards reads the cache. Interrupt and re-run it freely.

To connect a client, see [examples/](examples/). Captured output from both
demos is in [docs/sample-output.md](docs/sample-output.md), and
[docs/roadmap.md](docs/roadmap.md) covers what the missing pieces would need to
look like to compose with what is here.

## Tool surface

The tools never change. Synchronization alters the data behind them, never their
shape — the inverse of a design that keeps the corpus fixed and mutates the tool
catalog.

| Tool | Arguments | Returns |
|---|---|---|
| `search_letters` | `query`, `k`, filters (`recipient`, `office`, `cfr`, date range), `as_of` | top-k chunks, each with full provenance |
| `get_letter` | `letter_id`, `version` | full text, metadata, every known version |
| `violation_trends` | `provision` prefix, date window | letters citing each provision, top recipients |
| `list_updates` | `since` | committed changes since a timestamp |
| `corpus_status` | — | corpus size, retained versions, last commit, ingestion cost |

The first four are the paper's Table I. `corpus_status` is an operational
addition — it is what makes freshness observable in a demo.

Resources: `warnsync://manifest` (one row per letter — subscribe here) and
`warnsync://letter/{letter_id}`.

## Results

Four conditions, one corpus, one store, one embedder — differing only in *when
ingestion happens relative to the query*. Corpus of 500 generated letters, 10 update cycles,
run on Python 3.13.7 / macOS arm64.
Reproduce with `python experiments/run.py`; raw output is in
[experiments/results.json](experiments/results.json).

| | B1 static | B2 full re-index | B3 synchronous | **WS (WarnSync)** |
|---|---|---|---|---|
| Corpus reprocessed per update | 0.0% | 99.1% | 0.4% | **0.4%** |
| Chunks embedded per update | 0.0 | 728.4 | 2.7 | **2.7** |
| Time to queryable (median) | never | 389.8 ms | 185.1 ms | **113.3 ms** |
| Sustained throughput (8 qps offered) | 8.05 | 2.90 | 5.40 | **8.05** |
| Query latency p50 | 72.2 ms | 459.7 ms | 187.2 ms | **76.3 ms** |
| Query latency p95 | 75.4 ms | 488.3 ms | 195.2 ms | **132.4 ms** |
| Background update deadlines missed | n/a — never updates | 20 / 41 | n/a — updates on query path | **1 / 41** |
| Serves fresh content | no | yes | yes | **yes** |

**B1 is the ceiling, not a competitor.** It does no work and answers from a
frozen index, so its latency is the best any condition could achieve. The
result that matters is that **WarnSync matches it** — 8.05 qps against
B1's 8.05, p50 76.3 ms against 72.2 ms — while applying every
update B1 ignores, missing 1 of 41 deadlines.

**The two alternatives to asynchrony both cost the query path.** Rebuilding in
place (B2) drops sustained throughput to 2.90 qps — 2.8x fewer queries served —
and raises p50 latency 6.4x, while still missing 20 of 41 update deadlines.
Putting ingestion on the query path (B3) makes every query pay for it:
p50 rises 2.6x.

**Incremental updating is sound, not just fast.** After
10 update cycles, the incrementally-maintained index returns
**identical** top-10 results to a clean rebuild from the same corpus state
for all 12 of 12 evaluation queries (Jaccard
1.00, Kendall τ 1.00). It does not drift.
Answers to unchanged questions stay stable as the corpus grows
(mean Jaccard@10 0.994 between consecutive index states).

### What these numbers do not show

Stated plainly, because the gap between them and a retrieval-quality claim is
where this kind of result usually gets oversold:

- **No retrieval quality *in the table above*.** That run used the hashed
  bag-of-words placeholder, so Recall@k and nDCG@k against it would have been
  meaningless. Retrieval quality is now measured separately — see
  [Retrieval quality](#retrieval-quality) — and the two must not be read as one
  result: they use different embedders, and numbers from different embedders are
  not comparable.
- **No real corpus in this table.** The benchmark letters are generated and
  uniform in ways real enforcement letters are not. The live FDA poller and the
  crawled corpus exist (see [Fetching the real corpus](#fetching-the-real-corpus)),
  but this table was not re-run against them.
- **No live freshness lag.** The benchmark does not poll a real listing.
  Detection delay is excluded from "time to queryable" because it is bounded by
  the poll interval, which is a configuration constant, not a property of the
  system.
- **Ratios, not milliseconds.** The store is in-memory with a brute-force
  scan. Absolute latencies reflect that; only the comparisons are the result.

One caveat cuts *against* WarnSync's numbers and is worth stating: with a
placeholder embedder, embedding is so cheap that WarnSync's per-cycle cost is
dominated by the O(N) fingerprint scan rather than by embedding. The wall-clock
gap therefore **understates** what a real embedding model would show — compare
chunks embedded (728.4 vs 2.7, a
270x difference) for the ratio a real deployment would expose.

Methodology, including why load is offered open-loop and why the update cadence
is pinned, is documented in [experiments/README.md](experiments/README.md).

## Retrieval quality

Measured against a labelled query set of 28 questions
([`experiments/labeled_queries.jsonl`](experiments/labeled_queries.jsonl)) over
the crawled FDA corpus:

```bash
python experiments/retrieval_eval.py --corpus data/fda_cache --k 10 --compare-ann
```

Current result, from [`experiments/retrieval.json`](experiments/retrieval.json).
The run used 97 crawled letters and a FAISS flat index. 22 of the 28 questions
were scored; the other 6 had no relevant letter in that corpus.

| Embedder | Recall@10 | nDCG@10 | MRR |
|---|---|---|---|
| `HashingEmbedder` (hashed bag-of-words, 256-dim) | 0.655 | 0.535 | 0.564 |
| `SentenceTransformerEmbedder` (all-MiniLM-L6-v2, 384-dim) | **0.684** | **0.604** | **0.652** |

97 letters is a small sample, and the crawl has continued since. Treat these as
a snapshot and re-run before quoting them.

**Relevance is derived, not hand-assigned.** A letter is relevant to a question
if it cites the provision that question describes, and `extract_citations` pulls
those provisions out of the letter text — so the labels are reproducible from the
corpus by anyone, and there is no annotator-agreement statistic to report because
there are no annotators.

**The questions still test semantics.** No question contains its own provision
number. Q01 asks about "an out-of-specification result closed without
identifying a root cause", never "211.192", so a retriever cannot score by
string-matching a citation. That is what makes the comparison meaningful: on a
paraphrase pair like *"sterility assurance failure during aseptic filling"* and
*"microbial contamination of a product purporting to be sterile"*, which share no
content words, the hashed embedder scores cosine **0.000** and the neural
embedder **0.479**.

What this does not claim: provision-derived relevance is a proxy for human
judgment, not a substitute. It admits no partial relevance, treats every letter
citing a provision as equally relevant, and counts a letter that discusses a
violation without citing the provision as irrelevant. Report these as
"Recall@10 against provision-derived labels", with the derivation stated.

Questions with no relevant letter in the corpus are excluded and counted rather
than scored zero — scoring them would measure corpus coverage, not retrieval.

### ANN recall is measured, not assumed

`--compare-ann` reports what the approximation costs, because "we use an ANN
index" is not a result on its own. The FAISS `IndexFlatIP` path is exhaustive and
agrees with the pure-Python oracle exactly (recall@10 = 1.0000, max score
difference 3.9e-08 — float32 rounding), which is why it, and not the approximate
index, is the reference for the equivalence experiment. `IndexHNSWFlat` is scored
against it. Two notes worth carrying into any write-up: HNSW recall on real
clustered embeddings runs far above its recall on random Gaussian vectors, so a
synthetic-vector benchmark understates it; and HNSW cannot delete, so superseded
chunks become tombstones filtered at query time, with the carrying cost exposed
as `tombstone_fraction`.


## How it works

```
  ┌─ background ingestion plane ─────────────────────────────┐
  │  source.fetch()  →  SHA-256 diff  →  parse · chunk ·     │
  │                     vs manifest      embed  →  stage v+1 │
  └──────────────────────────────┬───────────────────────────┘
                                 │ atomic alias swap + change event
                    ┌────────────▼────────────┐
                    │  versioned hybrid store │
                    │  manifest + vectors     │
                    │  tombstoned versions    │
                    └────────────┬────────────┘
                                 │ reads through the current-version alias
  ┌──────────────────────────────▼───────────────────────────┐
  │  MCP server: 5 tools, 2 resources                        │
  │  ──── ResourceUpdated / ResourcesListChanged ───→ agent  │
  └──────────────────────────────────────────────────────────┘
```

Ingestion latency is never on the query path. A pass fetches the corpus,
fingerprints each document against the manifest, and processes only what
changed. Each changed document is staged in full as version *v+1* and made
visible by flipping a single alias entry, so a concurrent read sees either *v*
or *v+1* and never a half-written document. The previous version is tombstoned
rather than deleted.

Five properties fall out of that, and each is covered by tests:

- **Freshness** — a new document is queryable one poll interval plus one
  ingestion pass after it appears. `test_server_stdio.py` measures this over a
  real connection.
- **Availability** — queries are served throughout ingestion. There is no
  rebuild step and no downtime.
- **Auditability** — every hit carries `letter_id`, `version`, `chunk_id` and
  `ingested_at`. Superseded versions stay readable, and `as_of` replays a query
  against the corpus as it stood at any past instant, so an answer given last
  quarter can be reproduced against the corpus that produced it.
- **Protocol-native change signaling** — commits publish `ResourceUpdated` for
  the manifest, plus `ResourcesListChanged` when documents are added or
  withdrawn. Events carry no payload; a client learns only that something moved
  and refetches what it depends on, which is why a duplicated or dropped event
  costs a refetch and nothing worse.
- **Incremental, idempotent ingestion** — unchanged content produces an
  identical fingerprint and is skipped. Re-running a pass is a no-op.

A withdrawal is recorded as a new version with `status: withdrawn`, not as a
deletion: it disappears from search but stays readable at its prior version.
A corpus that cannot state that a document was withdrawn cannot support an audit.

## Extending it

```python
from warnsync_mcp import SyncEngine, VersionedStore
from warnsync_mcp.models import SourceRecord
from warnsync_mcp.server import build_server

class MyListingSource:
    def fetch(self) -> list[SourceRecord]:
        ...  # poll your listing, return one record per document

store = VersionedStore(embedder=my_embedder)          # any text -> vector callable
engine = SyncEngine(store, MyListingSource(), embedder=my_embedder)
handle = build_server(store, engine, poll_interval=300)
```

The store keeps documents and the manifest in memory by design; it is a
reference implementation. By default the store scans its own vectors. Pass
`index=` to use a `ChunkIndex` from `index.py` instead: `BruteForceIndex` (the
exact oracle), or `FaissFlatIndex` or `FaissHnswIndex` with the `eval` extra. Persisting the store (Postgres, for example) is a contained
change because its method surface is small. The default `HashingEmbedder` needs
no model download, so the tests and demos run anywhere. Use
`SentenceTransformerEmbedder` (or your own) for any retrieval-quality claim.

## Sample corpus

Every bundled letter is **synthetic** — invented firms, dates and findings,
each marked `"synthetic": true` and banner-tagged in its own text. Nothing here
reproduces a real FDA warning letter. They are written in the register of real
enforcement correspondence and cite real CFR provisions because that is what the
citation extractor, the chunker and the retriever need in order to be exercised
meaningfully. See [data/README.md](data/README.md).

## A note on the protocol revision

Subscription streams here use `subscriptions/listen` (SEP-2575), the mechanism
in the 2026-07-28 MCP revision. The paper describes the same notify-then-fetch
pattern in the older `resources/subscribe` +
`notifications/resources/updated` vocabulary. The wire spelling changed; the
design argument did not. Clients on earlier revisions use `subscribe_resource()`
and receive change notifications through `message_handler`.

## Repository layout

```
src/warnsync_mcp/
  models.py      immutable data types
  embedding.py   tokenizing, chunking, the hashed and neural embedders
  index.py       vector indexes: exact oracle, FAISS flat, FAISS HNSW
  sources.py     CorpusSource / MetadataExtractor + fingerprinting
  fda.py         the live FDA poller: listing, bodies, offices, disk cache
  store.py       versioned store: alias swap, tombstones, hybrid search
  ingest.py      change detection and incremental ingestion
  server.py      MCP tools, resources, commit-and-notify
scripts/         demos, the corpus crawler, the OpenMP fix
experiments/     evaluation harness (run.py), freshness replay, notification
                 timing, retrieval eval, labelled query set, results
tests/           unit tests + stdio integration tests
docs/            sample output, roadmap, results tables (LaTeX), screenshots
data/            synthetic corpus; data/fda_cache/ holds the crawled real one
                 (git-ignored; rebuild with scripts/fetch_corpus.py)
```

## License

MIT — see [LICENSE](LICENSE).
