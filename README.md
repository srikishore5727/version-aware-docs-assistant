# Version-Aware Docs Assistant

[![CI](https://github.com/srikishore5727/version-aware-docs-assistant/actions/workflows/ci.yml/badge.svg)](https://github.com/srikishore5727/version-aware-docs-assistant/actions/workflows/ci.yml)
[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-3776AB.svg)](https://www.python.org/downloads/)

Ask a question about a product's API and get a short answer grounded in the exact document and version it came from.

**Live:** <https://vada-nds8.onrender.com> - free Render instance, kept warm by `.github/workflows/keepalive.yml`. If it has been idle for more than 15 minutes, the first visit can take ~40 s while the container wakes.


## Problem

A software vendor maintains API references, migration guides, and changelogs across multiple product versions. Developers waste time cross-referencing pages and still make integration errors, because no system answers a version-specific question with the exact source.

## Status

**v1.0.0 — released 29 October 2026.**

All 20 days are complete. The app answers version-specific questions from the
sample corpus, refuses to answer when the docs cannot support a claim, and
shows the exact page behind every citation.

## What's in 1.0

- Hybrid retrieval (BM25 + Gemini embeddings, fused by RRF) over 12 docs and
  60 chunks in v1, v2, and v3.
- Grounded answers with code-validated citations; an uncited draft is withheld
  and the response becomes `not_found`.
- Source cards with version, status, section, last-updated date, excerpt, and a
  link to the exact page.
- Version and document-type filters, a superseded-document notice, a measured
  relevance floor, and a computed confidence row.
- A 30-question golden set (recall@5 1.00, MRR 0.91) that fails CI below 0.85.
- JSON request logs, `/api/metrics`, feedback capture, index freshness, dark
  mode, and a bounded answer cache with a benchmark.

## Quick start

Requires Python 3.10 or newer.

```bash
python -m venv .venv

# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
cp .env.example .env       # add GEMINI_API_KEY for hybrid mode
uvicorn app.main:app --reload
```

- Health check: <http://127.0.0.1:8000/health>
- Search UI: <http://127.0.0.1:8000/>
- API docs: <http://127.0.0.1:8000/docs>

## Tests

```bash
pytest
```

## Evaluation

`eval/golden_set.json` holds 30 question → expected-document pairs covering every
document in the corpus. The harness scores retrieval only, so it needs no API
key and no model call:

```bash
python -m app.evaluate
# cases: 30  recall@5: 1.00  mrr: 0.91
```

A case is a hit when a retrieved chunk's `doc_id` is in `expected_doc_ids`; the
first hit's rank feeds MRR. The run writes `data/eval/report.json` (gitignored)
for CI artefacts. Baseline with `gemini-embedding-001`: **recall@5 1.00, MRR
0.91**. The hermetic hashing baseline used in CI scores 0.93.

CI runs `python -m app.evaluate --min-recall 0.85` after the test suite: the
build fails if recall drops below 0.85, and the report is uploaded as an
artefact on every run.

## Corpus

`corpus/` holds 12 sample Markdown docs: 4 API reference pages, 4 migration
guides, and 4 changelog entries across versions v1, v2, and v3. Each file starts
with YAML front-matter:

```yaml
---
doc_id: api-users-create
title: Create user
product: Nimbus API
doc_type: api-reference        # api-reference | migration-guide | changelog
version: v3
status: current                # current | superseded
source_url: https://docs.nimbus.example/v3/users/create
last_updated: 2026-10-12
---
```

Load and chunk the corpus:

```python
from app.ingest import load_chunks

chunks = load_chunks("corpus")   # 12 docs -> 60 chunks today
```

Each chunk carries its document's version, type, status, source URL, and section
heading, so every later citation can name an exact source.

## Search

Chunks are indexed twice: a SQLite FTS5 keyword index and a Chroma vector
index built from Gemini embeddings. Queries hit both and are merged with
Reciprocal Rank Fusion, so paraphrases and exact identifiers both work.

```bash
python -m app.retriever          # rebuild both indexes (60 chunks)
```

Without an API key the app runs in keyword-only mode; with `GEMINI_API_KEY`
set it returns `"mode": "hybrid"`. Each result includes `matched_by`
(`keyword`, `vector`, or `both`).

Query it:

```bash
curl -X POST http://127.0.0.1:8000/api/search ^
  -H "Content-Type: application/json" ^
  -d "{\"query\": \"how do I paginate users\", \"limit\": 3}"
```

```json
{
  "query": "how do I paginate users",
  "count": 1,
  "results": [
    {
      "chunk_id": "migration-v2-to-v3-pagination::0",
      "doc_id": "migration-v2-to-v3-pagination",
      "title": "Pagination changes in v3",
      "doc_type": "migration-guide",
      "version": "v3",
      "status": "current",
      "source_url": "https://docs.nimbus.example/migrate/v2-to-v3/pagination",
      "last_updated": "2026-10-08",
      "section": "Pagination changes in v3",
      "text": "v3 replaces page-based pagination with cursor pagination.",
      "score": 2.65
    }
  ]
}
```

- `limit` defaults to 5 and is capped at 20.
- `version` is optional and restricted to `v1`, `v2`, or `v3`; anything else
  returns `400`. The response echoes the applied scope.
- `doc_type` is optional and restricted to `api-reference`, `migration-guide`,
  or `changelog`; it can be combined with `version`.
- An empty query returns `400`.
- A query with no matches returns `count: 0` and an empty `results` list.

## Ask

`POST /api/ask` retrieves chunks, asks Gemini to answer using only those chunks,
then validates every citation in code.

```bash
curl -X POST http://127.0.0.1:8000/api/ask ^
  -H "Content-Type: application/json" ^
  -d "{\"question\": \"Which field replaced user_name in v3?\"}"
```

```json
{
  "question": "Which field replaced user_name in v3?",
  "status": "answered",
  "answer": "In v3, the `display_name` field replaced `user_name` [3].",
  "sources": [
    {
      "index": 3,
      "title": "Create user",
      "doc_type": "api-reference",
      "version": "v3",
      "section": "Request body",
      "source_url": "https://docs.nimbus.example/v3/users/create"
    }
  ],
  "model": "gemini-3.1-flash-lite",
  "reason": "",
  "mode": "hybrid"
}
```

Behaviour:

- `status: not_found` when no chunk matches, the model refuses, or citations
  cannot be verified. A failed answer is never returned.
- Citations are checked in code: `[n]` must refer to a retrieved chunk, and
  grouped forms like `[1, 3]` are supported.
- Without an API key the endpoint returns a verbatim quote from the top chunk
  plus `[1]`, with `"model": "extractive"`.

## Metrics

Every `/api/*` call is timed and logged as one JSON line on stderr:

```json
{"duration_ms": 41.2, "endpoint": "/api/ask", "event": "request", "method": "POST", "status": 200}
```

`GET /api/metrics` returns per-process counters:

```json
{"requests": 12, "answered": 9, "not_found": 3, "errors": 0, "cache_hits": 4, "cache_misses": 8, "avg_ms": 38.4, "max_ms": 210.9, "slowest_endpoint": "/api/ask"}
```

Static assets and `/health` are not counted. Counters are per process, so a
multi-worker deployment needs a real metrics backend.

## Performance

`/api/ask` keeps a bounded in-process LRU of answers (`app/cache.py`). The key
holds the question, limit, version, document type, and the FTS5 file mtime, so
an index rebuild invalidates entries without a restart. `VADA_CACHE_SIZE`
defaults to 128; set it to `0` to disable caching.

```bash
python -m app.benchmark
# cases: 30, rounds: 2, hits: 30/60
# cold p50 ~1.2 s, warm p50 ~0 ms
```

The benchmark stubs generation with a valid citation, so it measures retrieval,
citation validation, and cache overhead without spending model quota. Live with
Gemini embeddings, the second identical ask drops from ~5.7 s to ~100 ms,
returns the same answer, and reports `"cached": true`.

## Index refresh

Editing a Markdown file does not update FTS5 or Chroma by itself. Check whether
the indexes match the corpus, then rebuild only when needed:

```bash
python -m app.refresh            # rebuild only when the corpus is newer
python -m app.refresh --force    # rebuild regardless
curl http://127.0.0.1:8000/api/index/status
# {"indexed":true,"documents":12,"chunks":60,"vectors":60,
#  "corpus_updated":"...","index_updated":"...","stale":false}
```

`GET /api/index/status` is read-only and safe to poll. Rebuilding is a CLI
action on purpose: there is no unauthenticated endpoint that can throw away the
index.

## Feedback

Two buttons under every answer ("Helpful" / "Not quite"). A click posts the
question and the verdict to `/api/feedback`; the UI says "Thanks - noted." and
never blocks the page on the request.

```bash
curl -X POST http://127.0.0.1:8000/api/feedback \
  -H "Content-Type: application/json" \
  -d '{"question":"How do I paginate users?","verdict":"helpful","version":"v3"}'

curl http://127.0.0.1:8000/api/feedback
# {"summary":{"total":1,"helpful":1,"not_helpful":0},"recent":[...]}
```

Rows are stored in `data/feedback.db` (gitignored), one table, no dashboard.
The question is stored with the verdict so a wrong answer can be reproduced.

## Interface

Open <http://127.0.0.1:8000/> for the app. It is plain HTML, CSS, and one
JavaScript file served from `app/static/`, styled with the approved brand
tokens - no build step.

- One question box, example chips, an answer panel, then the source cards.
- A sun/moon theme toggle in the header switches light and dark and remembers
  the choice.
- A version selector scopes both retrieval and the answer to v1, v2, or v3.
- A document-type selector narrows results to API reference, migration guide,
  or changelog. Both filters can be combined.
- Every `[n]` in the answer is a link: it jumps to the card it cites, which is
  briefly outlined so the evidence is obvious.
- Every card shows its citation number, version, `current` / `superseded`
  status, document type, section, last-updated date, an excerpt with the
  evidence text, and a link to the exact source page.
- When an answer cites a retired version, an amber notice above the answer says
  so in plain language. The model is told to prefer current docs, but the
  notice is computed from the cited metadata, so it cannot be missed.
- A confidence row under the answer says **high**, **medium**, or **low** and
  why ("5 sources agree · all from v3"). It is derived from the validated
  citations, never from the model's tone.
- `status: not_found` renders a calm "not found" panel instead of an error, and
  no source cards. A question that is out of scope (a recipe, the weather) hits
  the same path: the vector results fall below the relevance floor, so nothing
  is shown rather than five vaguely related pages.
- If `/api/ask` is unreachable the page falls back to `/api/search`, so you
  still get the matching documents.
- The JSON service map moved to `/api`; `/health`, `/docs`, and `/api/*` are
  unchanged.

## Accessibility

- The skip link is the first tab stop and jumps to a focusable results region.
- The status line is a polite live region, so a screen reader hears
  "4 sources for ..." without being read every card.
- Focus moves to the answer after a response (or to the results region when
  there is no answer panel), so keyboard users land on the result.
- Every control has a label, every citation says "Jump to source 2", and the
  example chips are a labelled group.
- Visible `:focus-visible` rings on inputs, selects, buttons, chips, citations,
  and footer links.
- A sun/moon theme toggle sits in the header. The page follows the system
  preference until the reader chooses light or dark; that choice is stored in
  `localStorage` and applied as `data-theme` on `<html>` before first paint, so
  there is no flash. A stored choice keeps winning if the OS preference changes.
  The icon always shows the theme the button switches to, and `aria-pressed`
  reports whether dark is on.
- Dark mode is implemented twice on purpose: `prefers-color-scheme` (no stored
  choice) and `[data-theme="dark"]` (explicit choice). `tests/test_brand.py`
  fails if the two token blocks drift apart.
- Native `<option>`s get explicit `background` and `color`, because the popup is
  drawn by the OS and otherwise inherits dark page ink onto a white sheet.
- `prefers-reduced-motion` disables the skeleton shimmer, hover lifts, and
  smooth scrolling.

## Brand and design tokens

`app/static/app.css` opens with one token block. The palette, radii, elevation,
type stacks and easing are copied from `mockups/brand-guidelines.html`; the
component radii and supporting tints are the ones `mockups/design-system.html`
already uses. Everything below that block reads tokens only, so there is no raw
colour, radius, shadow or duration in a component rule.

| Group | Tokens |
|---|---|
| Core | `--ink` `--ink-2` `--muted` `--faint` `--line` `--line-2` `--paper` `--white` |
| Accent | `--accent` `--accent-2` `--accent-300` `--accent-ink` `--accent-soft` |
| Semantic | `--ok` `--ok-soft` `--warn` `--warn-soft` `--danger` |
| Radii | `--r-sm` `--r-md` `--r-lg` `--r-xl` `--r-full`, plus `--r-card` `--r-source` `--r-tag` `--r-cite` |
| Elevation | `--shadow-sm` `--shadow` |
| Type | `--font` `--mono` |
| Motion | `--ease` (cubic-bezier .2 .7 .3 1), `--t-fast` 120 ms, `--t-mid` 180 ms |

Rules the stylesheet follows, taken from the brand document:

- Indigo means interactive or cited. The primary button is indigo 600 and hovers
  to indigo 700; citations use indigo 100 with indigo 700 text.
- Amber is reserved for the not-found state and data-quality notices. That is why
  the miss panel and the superseded warning share `--warn-soft`.
- Focus is a 2 px indigo ring with 2 px offset. No component removes it.
- Body text is 15 px / 1.6, headings tighten as they grow, and code is always
  monospace.
- Motion is 120 ms for colour and focus, 180 ms for cards, nothing overshoots.

`tests/test_brand.py` parses both mockup files and fails if a brand token is
missing, a value drifts, a component introduces a raw colour, a `var()` is
undefined, or the dark theme stops using the brand hues.

## 20-day plan

| Day | Feature | Status |
|---|---|---|
| 1 | Application scaffold, health endpoint, CI | Done |
| 2 | Document ingestion and chunking | Done |
| 3 | Keyword search (SQLite FTS5) and `/api/search` | Done |
| 4 | Embeddings, Chroma, hybrid retrieval | Done |
| 5 | Grounded answer generation with citations | Done |
| 6 | Search UI with source cards | Done |
| 7 | Answer panel and citation links | Done |
| 8 | Version filter | Done |
| 9 | Document-type filter | Done |
| 10 | Superseded-document handling | Done |
| 11 | Not-found and low-confidence path | Done |
| 12 | Golden-set evaluation harness | Done |
| 13 | Evaluation in CI | Done |
| 14 | Confidence and explanation panel | Done |
| 15 | Logging and metrics | Done |
| 16 | Answer feedback capture | Done |
| 17 | Index refresh job | Done |
| 18 | Accessibility and dark mode | Done |
| 19 | Performance tuning | Done |
| 20 | v1.0.0 release | Done |

## Deployment

Live at **<https://vada-nds8.onrender.com>**.

The app ships as a Docker image and deploys to Render straight from this
repository. The free plan runs one container, uses `/health` as its health
check, and rebuilds the index from `corpus/` at boot, so a deploy needs nothing
beyond the `GEMINI_API_KEY` secret.

- Image: `Dockerfile` (Python 3.11, `uvicorn` bound to `$PORT`)
- Blueprint: `render.yaml` (free plan, Singapore, auto-deploy on `main`)
- Keep-alive: `.github/workflows/keepalive.yml` pings `/health` on a 10-minute schedule
  so the free instance does not sleep in front of a reviewer. GitHub may delay
  scheduled runs, so a ping can land on a sleeping instance: the workflow retries
  for up to ~14 minutes while Render boots instead of failing on the first 503.
- Guide: [Deployment](docs/DEPLOYMENT.md) - setup, verification, cold starts, troubleshooting

## Documentation

- [Changelog](CHANGELOG.md) - release history
- [Product requirements](docs/PRD.md)
- [Deployment](docs/DEPLOYMENT.md) - container, Render blueprint, verification steps
- [RAG architecture](docs/RAG_ARCHITECTURE.md) - pipeline, prompt contract, failure behaviour
- [Project memory](PROJECT_MEMORY.md) - read this before continuing the build
- [Programme review brief](docs/demo-brief.html) - the product, the build, and the demo script on one page
- [UX mockup](https://srikishore5727.github.io/version-aware-docs-assistant/ux-mockup.html)
- [Brand guidelines](https://srikishore5727.github.io/version-aware-docs-assistant/brand-guidelines.html)
- [Design system](https://srikishore5727.github.io/version-aware-docs-assistant/design-system.html)

## Author

Sri Kishore S
