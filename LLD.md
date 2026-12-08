# Low-Level Design — Version-Aware Docs Assistant (VADA)

## 1. Modules and Key Functions

### `app/ingest.py`
- `load_chunks(corpus_dir)` → `list[Chunk]`
- Parses YAML front matter: `doc_id`, `title`, `product`, `doc_type`, `version`, `status`, `source_url`, `last_updated`.
- Splits by heading into ~500-character chunks with 80-character overlap.
- `Chunk` fields: `chunk_id`, `doc_id`, `title`, `doc_type`, `version`, `status`, `source_url`, `last_updated`, `section`, `text`.

### `app/search.py`
- `build_index(chunks)` → SQLite FTS5 table with BM25 weights and title/section boosts.
- `keyword_search(query, limit=5, version=None, doc_type=None)` → `list[SearchResult]`.
- Parameterised `AND column = ?` filters prevent injection; unknown version/doc type returns 400 at API layer.

### `app/embeddings.py`
- `GeminiEmbeddings` using `gemini-embedding-001` (768d) through the OpenAI-compatible endpoint.
- `HashingEmbeddings` offline fallback; reports `calibrated = False` so the relevance floor is skipped.
- `embed(text) -> list[float]`.

### `app/vector_store.py`
- Chroma collection wrapper, cosine distance, metadata `where` / `$and` filters.
- `query(vector, limit, version, doc_type)` → scored results.

### `app/retriever.py`
- `build_index()` builds both indexes (60 chunks).
- `hybrid_search(query, limit=5, version=None, doc_type=None)`:
  1. keyword and vector searches,
  2. drop vector hits below `MIN_SIMILARITY = 0.60` when calibrated,
  3. fuse with RRF: `score = Σ 1 / (60 + rank)`,
  4. subtract `SUPERSEDED_PENALTY = 0.0015` from superseded chunks after fusion,
  5. sort and return `SearchResult` with `matched_by`.
- `normalize_version()` → `v1|v2|v3`; `normalize_doc_type()` → `api-reference|migration-guide|changelog`.

### `app/answer.py`
- `generate_answer(question, chunks, limit=5)`:
  - builds numbered context from retrieved chunks,
  - calls Gemini `gemini-3.1-flash-lite` with a strict "answer only from context, cite [n], else refuse" contract,
  - validates every `[n]` / `[1, 3]` citation in code; one retry then `not_found`,
  - computes `confidence` (`high`/`medium`/`low`) and `reasons` from validated sources,
  - computes `notice` when validated citations cite a retired version.
- `Answer` fields: `status`, `answer`, `sources`, `model`, `reason`, `notice`, `confidence`, `reasons`.

### `app/main.py`
| Endpoint | Method | Behaviour |
|---|---|---|
| `/health` | GET | Liveness for Render. |
| `/docs` | GET | FastAPI OpenAPI UI. |
| `/api/search` | POST | Hybrid retrieval with optional version/doc-type filters; 400 on empty query or invalid filter. |
| `/api/ask` | POST | Grounded answer, citations, source cards, `cached` flag. |
| `/api/metrics` | GET | Request counters, answered/not_found/errors, avg/max latency, cache hits. |
| `/api/feedback` | POST/GET | Store/retrieve helpful/not-quite verdicts with question context. |
| `/api/index/status` | GET | Doc/chunk/vector counts, corpus/index timestamps, stale flag. |

### `app/cache.py`
- Thread-safe LRU, `VADA_CACHE_SIZE = 128` (`0` disables).
- Key = normalised question + limit + version + doc type + FTS5 mtime.
- Failed/generation-failed answers are never cached.

### `app/observability.py`, `app/feedback.py`, `app/refresh.py`, `app/evaluate.py`, `app/benchmark.py`
- One JSON request line per `/api/*` call; per-process counters.
- Feedback stored in SQLite `data/feedback.db`.
- `refresh()` rebuilds indexes only when corpus is newer; CLI `--force`.
- Golden-set evaluator scores retrieval only; CI gate `--min-recall 0.85` writes `data/eval/report.json`.
- Benchmark stubs generation to measure retrieval, validation, and cache overhead.

## 2. Algorithms

- **RRF fusion:** `score = Σ 1/(60 + rank)` across keyword and vector result lists; no score normalisation needed.
- **Relevance floor:** only applied when `embedder.calibrated` is true; vector hits below 0.60 dropped before fusion; if best hit below floor, retrieval returns `[]`.
- **Superseded handling:** penalty applied after fusion, only breaking near-ties (one RRF rank step ≈ 0.016).
- **Citation validation:** regex for `[n]` and `[1, 3]`; each index must map to a retrieved chunk; one retry, then `not_found`.
- **Confidence rules:** high = 2+ sources, one version, all current; medium = single source, mixed versions, or superseded; low = not_found or extractive.

## 3. Configuration

`GEMINI_API_KEY`, `VADA_EMBEDDING_MODEL` (`gemini-embedding-001`), `VADA_LLM_MODEL` (`gemini-3.1-flash-lite`), `VADA_EMBEDDINGS` (`gemini|hash|off`), `VADA_CACHE_SIZE`, `VADA_FEEDBACK_DB`.

## 4. Testing

- `pytest` with `tests/conftest.py` forcing offline embeddings and temp indexes.
- 186 tests across health, ingestion, search, hybrid, answer, UI, thresholds, evaluation, metrics, feedback, refresh, cache, benchmark, accessibility, brand, theme.
- CI: install deps → pytest → `python -m app.evaluate --min-recall 0.85` → upload report.

## 5. Deployment

- `Dockerfile`: Python 3.11 slim, uvicorn bound to `$PORT`, index rebuild at boot.
- `render.yaml`: free-plan Docker service, `/health` check, `GEMINI_API_KEY` secret, auto-deploy on `main`.
- Live: https://vada-nds8.onrender.com/
