# README-FOR-AGENTIC-AI.md — ognex-rag

Instructions for AI agents working on this app. **Last verified against code + live system: 2026-12-27.**

This file was created fresh 2026-12-04 (no prior agent-facing README existed) and re-verified
2026-12-27; it is itself tracked in git (commit `987d24b`, 2026-12-05). Verification covered:
systemd units in BOTH scopes (system + user), socket listeners, health probes, cloudflared
routing, the llm-gateway ingress, git log/status, every backend module (2,934 lines in
`ognex/` + 8-line `run.py`), frontend core (api.ts, richText.ts, sw.js, main.tsx, App.tsx,
ChatPage flow), read-only SQLite inspection (ognex.db + chroma.sqlite3), and both quality
gates (ruff, tsc). No app code was changed by the 2026-12-27 passes (comments only); a later
pass fixed the model config and the `:5000` port references in the user-facing docs.
**No stray agent-related markdown files exist in this repo** — this file is the only
agent-facing doc. The only other .md files are user-facing docs, all verified current and KEPT:

| File | Status |
|---|---|
| `README.md` (root, 6,836 B) | User-facing quick start + architecture diagrams. Current; app on `:5055`, `:5000` documented as the llm-gateway ingress. KEEP. |
| `docs/API.md` | Full route reference (user-facing). Current; base URL `:5055`, `api_base` `:5000/v1` = llm-gateway ingress. KEEP. |
| `docs/ARCHITECTURE.md` | Component/pipeline deep dive (user-facing). Accurate vs code; names the llm-gateway ingress (`:5000`) and the app port `:5055`. KEEP. |
| `frontend/README.md` | Frontend overview. Current; proxy target `VITE_BACKEND_PORT` (`5055` here), `:5000` noted as the llm-gateway ingress. KEEP. |

This file **complements** those docs — it does not duplicate them. The `:5000` port drift in
those docs was fixed 2026-12-27 (see Gotcha 4); record any future drift here.

---

## 1. What this app is

**Ognex RAG** is a single-tenant, self-hosted PDF question-answering assistant. Upload a PDF,
pick it as the knowledge base, and chat with it; answers stream back with page-level
citations (`file.pdf, page N to M`) merged from per-page provenance tags injected at ingest.

- **Backend**: Flask 3.1.3 + LangGraph 1.2.22 `StateGraph` query pipeline, embedded ChromaDB
  1.5.9 (persistent, cosine HNSW), SQLite in WAL mode, local ONNX embeddings
  (all-MiniLM-L6-v2, 384-dim, CPU) with a deterministic lexical-hash fallback.
- **Frontend**: React 19.3.1 + Vite 7.3.8 + TypeScript 5.9.3 + Tailwind 4 PWA
  (installable, network-first service worker).
- **LLM**: any OpenAI-compatible endpoint. Live config points at the **llm-gateway ingress**
  (`http://127.0.0.1:5000/v1`, a Go service in `~/Desktop/llm-gateway` that fronts
  token-tracker), model `deepseek-v4.1-flash-1214:763b-a8b-a16b-fp8fp4-dsgx10-gb10`, context
  window 1,048,576. **Cross-app dependency — see Gotcha 2; the model-id mismatch was resolved
  2026-12-27.**
- **Public URL**: `https://rag.ngweide.net` (cloudflared → vite dev server :5731, direct;
  no gateway/proxy entry for this app).
- **Auth**: none, by design (single-tenant). See the Security section — this is the most
  important thing to understand before touching anything here.
- **License**: MIT, © 2026 ngweide88. Remote: `git@github.com:ngweide88/ognex-rag.git`.
- **Not related to ognex-harness**: the sibling unit names `ognex-backend`/`ognex-frontend`
  belong to THIS app. ognex-harness uses `ognex-harness-backend`/`ognex-harness-vite` and is
  a separate codebase (see its own README).

**Timeline**: built Nov 17–18 2026 (first launch Nov 17 19:29; initial commit Nov 18 00:17;
follow-up commits Nov 22 11:20, Dec 5 17:21, and Dec 27 12:36 (docs/config refresh = HEAD)).
Dormant since; **last actual use Dec 2 18:02–18:03** (two saved chats total). No predecessor
repo — fresh `git init`.

---

## 2. Live state (verified 2026-12-27)

### Units (SYSTEM scope, `/etc/systemd/system/`, both enabled, both active)

| Unit | Runs | Key facts |
|---|---|---|
| `ognex-backend.service` | `.venv/bin/python run.py` in `backend/` | User=weide; `Environment=APP_DEBUG=false`; Restart=always/3s; After+Wants=network-online.target; active since boot Sun 2026-12-27 10:51:46; NRestarts=0; MainPID **5529** = the :5055 listener. |
| `ognex-frontend.service` | `/usr/bin/npm run dev -- --host 0.0.0.0 --port 5731` in `frontend/` | Env: `HOME=/home/weide`, `NODE_ENV=development`, **`VITE_BACKEND_PORT=5055`**; Restart=always/3s; After=network-online.target **+ ognex-backend.service but NO Wants=** (ordering only — Gotcha 14); active since same boot; NRestarts=0; MainPID **5530** (npm) → node listener pid **5798** (esbuild service child 5952). |

The frontend unit runs the **Vite dev server in production** (third app on this box using the
production-as-dev-server pattern; see ognex-harness and milk). Frontend edits hot-reload
live; backend edits need `sudo systemctl restart ognex-backend` (user action).

### Sockets

| Listen | Process | Notes |
|---|---|---|
| `127.0.0.1:5055` | python pid 5529 | Flask backend — **localhost-only**; the only direct defense of the zero-auth API. |
| `0.0.0.0:5731` | node pid 5798 | Vite dev server (LAN + tunnel exposed). |
| `0.0.0.0:5000` | llm-gateway pid 2905 | **llm-gateway ingress** (`-mode ingress`, Go) — ognex-rag's LLM endpoint; fronts llm-gateway :5001 and token-tracker fallback :5002. Not this app's process. |

### Routing chain

`cloudflared config.yml:89-90`: `rag.ngweide.net → http://localhost:5731` **direct**.
No gateway/proxy entry for this app (the Go llm-gateway only fronts model traffic).

Vite (`vite.config.ts`): `server.host=true`, `port=5731`, `strictPort`, `allowedHosts=true`;
proxy `/api` → `http://127.0.0.1:${VITE_BACKEND_PORT || "5000"}` with `changeOrigin:true`
and a rewrite that strips the leading `^/api`. So browser `/api/chat` → vite :5731 →
`POST 127.0.0.1:5055/chat`.

### Probes (GET-only, health-only)

| Probe | Result |
|---|---|
| `curl :5731/` | 200 (vite HTML shell) |
| `curl :5055/` | **404** — root is unrouted by design; use `/health` |
| `curl :5055/health` | 200 `{"app":"Ognex RAG","context_window":1048576,"knowledge_bases":1,"llm_model":"deepseek-v4.1-flash-1214:763b-a8b-a16b-fp8fp4-dsgx10-gb10","status":"ok"}` |
| `curl https://rag.ngweide.net/` | 200 |

`/health` echoes `runtime_settings.json`, which names the served model id
(`deepseek-v4.1-flash-1214:…`) — Gotcha 2 resolved.

### Git

- 4 commits: `526d8c2` 2026-11-18 00:17 "chore: initial commit" (84 files);
  `21d0460` 2026-11-22 11:20 "Update endpoint metadata definitions";
  `987d24b` 2026-12-05 17:21 "Add agentic AI onboarding guide for the repository";
  `e0d8f26` 2026-12-27 12:36 "Update agentic AI docs and refine backend configuration and
  helpers" (**HEAD**, main, level with `origin/main`).
- Tree **DIRTY** — uncommitted 2026-12-27 doc edits (`README.md`, `docs/API.md`,
  `docs/ARCHITECTURE.md`, `frontend/README.md`, this file); `backend/.env` and
  `data/runtime_settings.json` are gitignored. No commits were made.
- 85 tracked files (84 + this README). **No `.gitattributes` in this repo.**
- `endpoint_metadata.json` IS tracked (see Gotcha 5) — commit `21d0460` is the precedent
  for a UI-rewrite landing in git.

### Runtime data state (`backend/data/` + `backend/logs/`, gitignored)

| Item | State (Dec 27) |
|---|---|
| `data/ognex.db` | 28,672 B, mtime **Dec 2 18:03**; `ognex_chat_history` = **2 rows**, `ognex_task` = 0 rows. |
| `data/chroma/` | `chroma.sqlite3` registers **exactly 3 collections**: `kb_active_mobility_act_2017_large/medium/small` (2 segments each). **6 UUID dirs on disk → 3 orphan dirs** chroma ignores (Gotcha 8). |
| `data/pickle/` | 5 files = **1 knowledge base** `active_mobility_act_2017`: `{docstore, medium_docstore, small_docstore, parent_chunks, metadata}.pkl.gz` (Gotchas 6–7). |
| `data/pdf/` | 1 file (the source PDF). |
| `data/runtime_settings.json` | 168 B, Dec 27: api_base `http://127.0.0.1:5000/v1`, api_key `"EMPTY"` (placeholder — safe to reference, NOT a secret), model `deepseek-v4.1-flash-1214:763b-a8b-a16b-fp8fp4-dsgx10-gb10`, context_window 1048576. |
| `backend/endpoint_metadata.json` | 1,508 B, Nov 18 09:23, **TRACKED**: ok:true, 11 models, api_base `http://127.0.0.1:5000/v1`. |
| `logs/queries.csv` | 2,265 B, Dec 2 18:02. **Contains user prompt text — never copy contents** (row counts/dates OK). |
| `logs/node_timings.csv` | 429 B, Dec 2 18:03 — per-query per-node latencies. |

The single KB is **active_mobility_act_2017** — a Singapore statute (public document,
NOT personal data). Last app use: **Dec 2 18:03**.

`runtime_settings.json` names `deepseek-v4.1-flash-1214:763b-a8b-a16b-fp8fp4-dsgx10-gb10`,
which is present in the endpoint's current `/v1/models` (Gotcha 2, resolved).

### Versions

- Backend venv (`backend/.venv`): Python **3.12.3**; flask 3.1.3, langgraph 1.2.22,
  langchain-core 1.8.1, chromadb 1.5.9, openai 2.54.0, numpy 2.5.5, scikit-learn 1.9.1,
  pymupdf 2.1, python-dotenv 1.2.4, requests 2.34.2, beautifulsoup4 4.15.0,
  **ruff 0.17.5 (installed — the backend gate)**, uvicorn 0.54.0 (installed, **unused**).
  No gunicorn. No tests/ directory.
- Frontend (`frontend/node_modules`): react/react-dom 19.3.1, vite 7.3.8, typescript 5.9.3,
  tailwindcss 4.3.5, react-router-dom 7.18.5, react-markdown 10.1.0, remark-gfm,
  @vitejs/plugin-react 5.2.0, lucide-react 0.544.0, @tailwindcss/typography.
- Node on PATH: **24.22.3** (npm 11.19.1) — fine here (this app has no vitest; the Node-25 ×
  vitest localStorage failure that hit ognex-harness cannot occur).

---

## 3. Security — zero-auth, publicly exposed (REPORT-ONLY)

This is deliberate single-tenant design, stated in the user's own docs (`docs/API.md`:
"single-tenant with **no authentication and no accounts**… add an auth layer in front of
Flask before deploying as multi-user"; `docs/ARCHITECTURE.md` recommends OIDC/JWT).
But the app is reachable at `rag.ngweide.net` **without any login**. An unauthenticated
visitor can:

- **Chat** — every message spends tokens through the llm-gateway ingress (:5000) and hits
  the GB10 model.
- **Upload/delete knowledge bases** (`POST /add_new_knowledge_base`, `DELETE /delete_knowledge_base`) —
  can also evict the user's only KB.
- **Read/rename/delete chat history** (all history routes).
- **Read settings** (`GET /settings` — masks the key) and **change them** (`PUT /settings`,
  `POST /models`): the endpoint-fetch validates an **attacker-supplied `api_base`** by
  issuing a server-side `GET {base}/models` — an SSRF-ish probe vector against the internal
  network.
- Vite runs with `host:true` + `allowedHosts:true` → **DNS-rebinding reachable** even
  though the tunnel is the intended path.

The **only** direct defense is that the Flask backend binds `127.0.0.1:5055` — everything
arrives through the vite proxy, which does not filter.

Key hygiene: `backend/.env` holds `LLM_API_KEY` — agents must **never read or print its
value** (grep non-secret keys only). `runtime_settings.json`'s `api_key` is the literal
`"EMPTY"` placeholder (safe). The API masks keys everywhere in responses
(`api_key_set` boolean; `EMPTY`/`NONE`/`NOT-NEEDED` are treated as unset).

**Do not fix any of this from an agent session.** Surface it to the user; the auth decision
is theirs. (Same report-only treatment as milk's public API.)

---

## 4. Architecture — backend

All paths relative to `backend/`. 2,934 lines in `ognex/` + 8-line `run.py` = 2,942 total.

### Module map (line counts)

| Module | Lines | Role |
|---|---|---|
| `ognex/backend.py` | 442 | Flask app factory + ALL routes |
| `ognex/langmodel/streamer_graph.py` | 458 | LangGraph pipeline + marker emission |
| `ognex/retriever/base.py` | 266 | Hybrid retrieval (cosine + MMR + RRF) |
| `ognex/runtime_settings.py` | 201 | UI-layer settings (data/runtime_settings.json) |
| `ognex/config.py` | 164 | Env-backed frozen dataclass `settings` (lru_cache singleton) |
| `ognex/langmodel/client.py` | 163 | OpenAI-compatible streaming client |
| `ognex/embeddings.py` | 153 | ONNX local embedder + hashing fallback |
| `ognex/constants.py` | 129 | Role constants + prompt builders |
| `ognex/database/chat_history.py` | 113 | Chat history CRUD (SQLite) |
| `ognex/retriever/vectorstore.py` | 102 | Chroma collections (naming, add, delete) |
| `ognex/helper.py` | 90 | Pickle IO, KB-name sanitiser, `log_query`, `merge_pages` |
| `ognex/cache/main.py` | 86 | In-process session store (TTL 6h / 500 sessions / 200 msgs) |
| `ognex/database/main.py` | 86 | SQLite WAL, per-op connections, schema init |
| `ognex/dataprep/main.py` | 65 | Ingestion orchestration + progress steps |
| `ognex/langmodel/helper.py` | 66 | `time_node` timing decorator → logs/node_timings.csv |
| `ognex/dataprep/steps/vector_store.py` | 54 | Embed + persist children (batches 64/512) |
| `ognex/database/tasks.py` | 52 | Ingest task rows (status 0/1/−1) |
| `ognex/tasks/runner.py` | 44 | ThreadPoolExecutor(2) task runner |
| `ognex/dataprep/steps/read_pdf.py` | 42 | PyMuPDF extraction + `<reference>` provenance tags |
| `ognex/dataprep/common/chunker.py` | 28 | Short-chunk recombination (min word count) |
| `ognex/dataprep/steps/parent_chunks.py` | 26 | Parent split (2400/25) + per-KB pickle cache |
| `ognex/dataprep/steps/metadata.py` | 25 | `{kb}_metadata.pkl.gz` — the READY marker |
| `ognex/dataprep/steps/child_chunks.py` | 24 | Per-granularity child split (overlap 0.05×size) |
| `ognex/langmodel/interface.py` | 17 | `initialise_streamer_from_config` |
| `ognex/cache/chat_history.py` | 14 | Session-cache message helpers |
| `ognex/cache/session_cache.py` | 9 | `insert_item_into_cache` / `get_and_clear_item_from_cache` (title, reference) |
| `ognex/exception.py` | 7 | `OgnexError` (400) / `KnowledgeBaseNotFound` (404) |
| `ognex/dataprep/common/text.py` | 7 | `normalize_text` (collapse dots/newlines/spaces) |
| `run.py` | 8 | Entry point (`app.run` per .env) |

### Query pipeline (`streamer_graph.py` — the heart)

```
guardrail ─┬─ unsecure ──────────────► exit_unsafe → END   ("⚠️ Your query appears to
           ├─ no-RAG ────────────────► construct_prompt       contain unsafe instructions…")
           └─ RAG ► sentence_structure_editor ► retrieve_context
                   ► rag_context_list_to_string ► process_reference
                   ► construct_prompt ► generate_response
                   ► yield_reference ► generate_title ► END
```

- **guardrail**: LLM classifier (`get_guardrail_prompt`) must answer exactly one lowercase
  word `secure`/`unsecure`; substring check decides routing. Strips a `ctx:` prefix before
  classifying, then re-expands it to `context: `. Informational safety/legal discussion is
  explicitly NOT flagged (per the prompt).
- **sentence_structure_editor**: rewrites the query using the previous user question
  (`user_messages[-2]` when ≥2 user turns); parses `<rewrite>…</rewrite>` +
  `<refers>yes|no</refers>`; the rewrite is applied only when `refers==yes`.
- **retrieve_context**: `ChromaRetriever.get_context(query)` → top `TOP_K_CONTEXTS`=3.
- **retrieval algorithm** (`retriever/base.py`): embed query once → for each child
  granularity (500/250/150 chars → large/medium/small collections): a plain cosine search
  (k = clamp(0.2×total_chunks, 150, 450)) **and** an MMR search (λ=0.9,
  top_n = min(150, hits), k = clamp(0.1×total, 90, 270)) → **6 ranked lists** →
  **RRF fusion** (score += 1/(60+rank+1)) → map parent doc_ids → each returned passage is
  the parent chunk **expanded ±800/1800 characters** into the joined docstore text.
  Parent docstore loads from `{kb}_docstore.pkl.gz`; a missing docstore raises
  `KnowledgeBaseNotFound` ("Re-ingest the document").
- **`clean_rag_context`** (in `construct_prompt`): strips `<ref>/<reference>` tags, the
  "Singapore Statutes Online / Current … PDF created date on:" header block, `[123/2020]`-
  style section markers, splits camelCase and digit-letter boundaries, collapses
  whitespace. **These heuristics are tuned for Singapore statute PDFs** — other document
  types may come out mangled (Gotcha 9).
- **construct_prompt**: history budget = `int((context_window − 4325 − 2500) × 2.5) − 500`
  characters (magic constants: reserve for system prompt + retrieved context, 2.5 chars-per-
  token heuristic, 500 margin); fills newest-first, then pops the last (the newest user turn
  is re-appended as `Document context\n {rag}\nUser query\n {qn}`). System prompt:
  no-RAG variant when `kb_name == ["None (No RAG)"]`, else the RAG variant (Context-N
  labels, no-fabrication rules).
- **generate_response**: streams via `chat_client.stream(..., max_tokens=ANSWER_MAX_TOKENS=
  1_000_000)`; every chunk goes out through LangGraph's **custom stream writer**
  (`stream_mode="custom"`); strips anything before a `</think>` the model may emit in
  content; computes `context_used = total_tokens − reasoning_tokens` (fallback
  prompt+completion−reasoning); caches the assistant message (with `ref_text` appended) in
  the session cache; emits the final `meta` event `{usage, context_used, context_window,
  model}`.
- **generate_title**: runs only for a chat's **first** user question; parses `<title>…</title>`;
  strips residual markup; falls back to the first 60 chars of the question for generic
  labels (`""`, "new chat", "chat", "title", "untitled"); caches the `title` item.
- **process_reference**: extracts `<reference>file.pdf, page N</reference>` tags from the
  retrieved contexts (injected at ingest by `read_pdf.py`), dedups, **merges contiguous
  page ranges** (`merge_pages`), builds `\n<ref>**References:**\n1. …</ref>`.
- **yield_reference**: writes the reference block after the answer.
- Auxiliary LLM calls (guardrail/rewrite/title) use `AUX_MAX_TOKENS=16_364`.

### Streaming protocol (verified end-to-end, code ↔ code)

`POST /chat` returns mimetype `text/event-stream` but writes **RAW text chunks — not SSE
frames**. The frontend reads the body with `getReader()`/`TextDecoder` and parses markers
in `lib/richText.ts`:

| Marker | Emitted by | Parsed by |
|---|---|---|
| `<think` + reasoning + `</think>` | `stream_response` opens with the literal `"<think"` (no `>`), closes when reasoning stops | `OPEN_THINK="<think"`, `CLOSE_THINK="</think>"`; unclosed = still streaming |
| `<ref>…</ref>` | `yield_reference` (after the answer) | stripped → `references[]` (numbering + `**References:**` header removed) |
| `<meta>{json}</meta>` | last event of `generate_response` | `extractMeta` → usage/context meter; a **partial** `<meta>…` is hidden until the closing tag arrives |

A mid-stream exception yields the literal text
`⚠️ The response could not be completed. Please retry.` into the stream.

### Ingestion pipeline (`dataprep/`, `tasks/runner.py`)

`POST /add_new_knowledge_base` (multipart `file`, **PDF-only** else 400; name sanitised by
`sanitise_knowledge_base_name` — basename, lowercase, spaces→`_`, strip `[^a-z0-9_-]`,
trim `_-`, cap 120, ValueError→400; **409** if the metadata pickle already exists;
glob-clears stale `<name>*` pickles from failed attempts; saves the PDF as `<name>.pdf`)
→ `submit_knowledge_base_task` (`ThreadPoolExecutor(max_workers=2)`, task_id = uuid4 hex,
`ognex_task` row PENDING "Queued") → `create_knowledge_base`:

1. `extract_pages` — PyMuPDF `get_text("text", sort=True)`, drops page-number-only lines,
   **prefixes every page with `<reference>{file}, page {N}</reference>`** (these survive
   chunking and become the citation list).
2. `combine_pages` → `normalize_text`. Empty result → ValueError "contains no extractable
   text" (→ task FAILED).
3. `build_parent_chunks` — RecursiveCharacterTextSplitter (size 2400, overlap 25) then
   `iterative_chunk_recombination` (merge adjacent fragments until ≥64 words each);
   **cached per KB** at `{kb}_parent_chunks.pkl.gz`. Empty → ValueError.
4. `clean_parent_chunks` normalises + strips HTML once per parent, then per granularity
   (sizes 500/250/150 = large/medium/small): `split_children` (overlap round(size×0.05))
   → `create_vector_database` (`replace=True`: delete the
   collection first; skip empty children; embed in batches of **64**; `add_documents` in
   batches of **512** with uuid4 ids and `doc_id`/`kb_name` metadata; **also writes a
   per-granularity docstore pickle** `{kb}[_{suffix}]_docstore.pkl.gz`).
5. `generate_metadata` — **LAST**, writes `{kb}_metadata.pkl.gz` (timestamp, total bytes
   across all `{kb}*` pickles, chunk_sizes). This file is the **ready marker**.

Progress updates (10% extracted / 40% child chunks / 70% embedded / 100% done) flow into
`ognex_task.status_text`; completion → COMPLETED "Success"; exception → FAILED
`"{Type}: {msg}"[:400]`.

### Retrieval-time KB semantics

`available_knowledge_bases()` = `["None (No RAG)"]` + sorted basenames of
`data/pickle/*_metadata.pkl.gz`-bearing KBs. **5 pickle files = 1 KB.** The health endpoint
reported `knowledge_bases: 1` accordingly.

### SQLite (`database/`)

`data/ognex.db`, `PRAGMA journal_mode=WAL`, **short-lived connection per operation**
(timeout 15, `check_same_thread=False`, `sqlite3.Row`), `db_cursor(commit=…)` context
manager rolls back on exception. Tables (prefix `ognex` from `DB_TABLE_PREFIX`, sanitised):

- `ognex_chat_history(id INTEGER PK AUTOINCREMENT, timestamp INTEGER, data TEXT /*JSON*/,
  name TEXT)` + index on timestamp DESC. `update` **appends** to the existing JSON;
  `replace` overwrites (used by undo); list = last 50 within 30 days bucketed into
  "Past 24 hours"/"Past week"/"Past month", title fallback `Chat #{id}`.
- `ognex_task(id PK, task_id TEXT UNIQUE, kb_name, timestamp, status INTEGER, status_text)`
  + index. Statuses: 0 Pending / 1 Completed / −1 Failed.

### Session cache (`cache/`) — in-process, volatile

`STORE` singleton: TTL **6 h**, max **500 sessions**, max **200 messages/session** (oldest
trimmed), OrderedDict LRU, RLock-guarded; also holds `title`/`reference` items per session.
**Lost entirely on backend restart** — unsaved chats die with the process; saved history
survives in SQLite.

### Embeddings (`embeddings.py`)

- `ChromaLocalEmbedder` — chromadb's `DefaultEmbeddingFunction` = ONNX
  **all-MiniLM-L6-v2, 384-dim, CPU** (~80 MB one-time download, cached by Chroma).
- `HashingEmbedder` — deterministic lexical fallback: blake2b feature hashing of words +
  `^token$` char trigrams, signed accumulation, dim = `EMBEDDING_DIM` (**default 1024**),
  L2-normalised.
- `FallbackEmbedder` — on the first primary failure, degrades to hashing **permanently for
  the process** (warning logged once). `build_embedder`: `EMBEDDING_PROVIDER`
  "hash"→hashing; "local"/"default"/"chroma"→Fallback(ChromaLocal, hashing); anything else
  → ValueError. Live value: `local`.
- **Dimension mismatch (Gotcha 10)**: 384 (ONNX) vs 1024 (hashing) — a KB ingested while
  ONNX was healthy cannot be queried by the fallback; it would need re-ingestion.

### Chat client (`langmodel/client.py`)

`OpenAICompatibleClient` (OpenAI SDK): base_url (already normalised to end in `/v1` by
`config._normalise_openai_base_url` / `runtime_settings._normalise_base`), `api_key or "EMPTY"`,
timeout `LLM_REQUEST_TIMEOUT`=600, `max_retries=2`, User-Agent `Ognex-RAG`.
`stream()` requests `stream_options={"include_usage": True}` and **retries without it on
HTTP 400/404/422** (servers that reject the option); normalises reasoning from
`reasoning_content` (SGLang/DeepSeek) or `reasoning`; logs time-to-first-token; yields the
usage as a final `TokenChunk`. `get_chat_client` caches by `(api_base, model, api_key)`;
`reset_chat_client()` runs after `PUT /settings`.

### Runtime settings (`runtime_settings.py`)

`data/runtime_settings.json` (api_base, api_key, model, context_window) — the **UI layer**
that overrides `.env` at request time. `load()` falls back to env defaults on missing/
corrupt file; `save()` is atomic (tmp + `os.replace` under RLock); `public()` masks the key
to `api_key_set`. `fetch_models(base, key, persist=True)` does `GET {base}/models`
(timeout 15) and **persists the result to `backend/endpoint_metadata.json` — a TRACKED
file** (Gotcha 5). `context_for()` scans `_CONTEXT_KEYS` (`context_length`, `max_model_len`,
`max_context_length`, `context_window`, `max_context`) for values >1024.
`ensure_initialized()` runs at app startup (exception-tolerant) and creates the file once
with the detected context window.

### Instrumentation (`langmodel/helper.py`)

`time_node` decorates 7 nodes (guardrail, sentence_structure_editor, retrieve_context,
process_reference, generate_response, generate_title, yield_reference); durations buffer
in a module dict under a lock and flush as **one CSV row per query** to
`logs/node_timings.csv` when the last node finishes (the flush is keyed on `generate_title`,
last in `NODE_ORDER`). `construct_prompt` is listed in `NODE_ORDER` but is **not** decorated,
so its column is always 0.0 and `yield_reference` has no column. Best-effort (OSError caught).
`log_query` (helper.py) separately appends Timestamp/KB Names/**Query text** to
`logs/queries.csv`.

---

## 5. Architecture — frontend

`frontend/src` ≈ 2,485 lines.

- **Routes** (`App.tsx`): `AppShell` layout wrapping index `ChatPage` and
  `/knowledge-bases` `KnowledgeBasePage`; `*` → `NotFoundPage`; all inside `ToastProvider`.
- **Bootstrap** (`main.tsx`): theme applied before first paint (localStorage
  `ognex.theme`, `dark` class on `<html>`, `prefers-color-scheme` fallback); StrictMode;
  BrowserRouter; **service worker registered on load** (`/sw.js`, failures swallowed).
- **Service worker** (`public/sw.js`): cache `ognex-shell-v1` precaches
  `/`, `/index.html`, manifest, icons 192/512; `skipWaiting` + `clients.claim`;
  **network-first** for same-origin GETs; **`/api/*` excluded entirely**; cache is only an
  offline fallback (navigations fall back to `/index.html`). No stale-HTML risk in dev.
- **API client** (`lib/api.ts`): `BASE = VITE_API_BASE_URL || "/api"` — `frontend/.env` is
  ABSENT, so everything goes through the vite proxy (`frontend/.env.example` documents
  `VITE_API_BASE_URL` for direct-backend setups). `request<T>` sets JSON or FormData;
  errors surface `body.error || body.message` as `ApiError.status`. `streamChat` is the raw
  text-chunk reader (see protocol above). The `api` object maps every backend route
  (settings GET/PUT, models POST, KB names/with-metadata/upload/delete/tasks, history
  list/by-id/save/undo/rename/delete).
- **Marker parser** (`lib/richText.ts`): `parseAnswer`/`parseReferenceBlock`/`extractMeta`
  — exactly matches the backend markers (`OPEN_THINK = "<think"`).
- **ChatPage** (`pages/ChatPage.tsx`, 442 L): `sessionIdRef` holds the session id; a new
  chat uses a client-generated id; after the first `saveHistory` returns an `id`, the ref
  **re-keys to `updateChatHistory_<id>`** (which the backend interprets as "update this DB
  record": int(id) + prepend the stored history). `streamChat` payload carries
  `chat_session_id` + `knowledge_base_names`; undo via `api.undoChat(sessionId)`;
  `extractMeta(buffer)` feeds the context meter.
- **Components**: Sidebar 286, ModelSettingsModal 239, KnowledgeBasePicker 97, Toast 89,
  Markdown 85 (react-markdown + remark-gfm + typography), ChatMessages 80, Modal 51,
  ContextMeter 50, AppShell 44, ThinkingBlock 43, Brand 27, References 24;
  `hooks/useTheme` 24; `pages/KnowledgeBasePage` 271 (upload/delete + 2 s task polling),
  `pages/NotFoundPage` 15; `lib/utils.ts` 48 (cn/formatBytes/formatDate/newId/copyText);
  `index.css` 244 (Tailwind + theme variables).
- **`lib/constants.ts` (38 B)**: `export const NO_RAG = "None (No RAG)"` — mirrors the
  backend constant. **Alive, not dead** (an earlier inventory note called it an empty file —
  that was wrong).
- **Types** (`types.ts`): mirrors backend shapes — `RuntimeSettings` with `api_key_set`
  boolean, `HistoryMessage {sender, content: unknown, context_used?, context_window?}`,
  `ChatTurnMeta`, `ModelsResponse`, `IngestTask` ("Pending"|"Completed"|"Failed").
- **Build/lint**: `npm run lint` = `tsc -b --noEmit` (**exit 0 ✓ 2026-12-27**);
  `npm run build` = `tsc -b && vite build` (writes gitignored `dist/` — **avoid**, Gotcha 13);
  no test script, no eslint. Single `tsconfig.json` (+ gitignored `tsconfig.tsbuildinfo`).
- **PWA**: `manifest.webmanifest` (name "Ognex RAG", short "Ognex", standalone,
  portrait-primary, theme `#4f46e5`, icons 192/512 + maskable); `index.html` title
  "Ognex RAG" with apple-mobile-web-app meta.

---

## 6. API surface (backend.py line refs)

| Route | Line | Notes |
|---|---|---|
| `GET /health` | :134 | Probe — status, model, ctx window, KB count |
| `GET /settings` | :148 | Public + cached model metadata; key masked |
| `PUT /settings` | :155 | Validates via fetch_models (model must exist on endpoint else 400; context_window int ≥1024 else 400); saves + `reset_chat_client` |
| `GET /models` | :192 | Live model fetch |
| `POST /models` | :196 | Preview fetch with candidate base/key |
| `POST /chat` | :207 | Validates session id + last message + KB names vs available (400 unknown); `updateChatHistory_<id>` prefix → update existing record (404 if missing); maps FE roles (`user`/`bot`) → BE (`user`/`assistant`); flattens multimodal content; `log_query`; streams raw text chunks |
| `GET /list_knowledge_base_names` | :268 | NO_RAG + ready KBs |
| `GET /list_knowledge_base_with_metadata` | :272 | + pickle metadata |
| `POST /add_new_knowledge_base` | :283 | multipart `file`; PDF-only 400; 409 if exists; returns task_id |
| `GET /list_knowledge_base_tasks` | :325 | Last 50 tasks |
| `DELETE /delete_knowledge_base` | :329 | Removes pickles + PDF + all 3 collections; 404 if nothing |
| `POST /undo_chat` | :356 | Trims trailing assistant+user turn (cache re-insert / DB replace) |
| `POST /save_chat_history` | :384 | Drains cache (pops title+reference items) → update or insert → id |
| `GET /list_chat_history` | :410 | Last-month buckets |
| `POST /get_chat_history_by_id` | :414 | Full record |
| `DELETE /delete_chat_history_by_id` | :422 | By id |
| `POST /rename_chat_history_by_id` | :429 | name[:120] |

Errors: `OgnexError`→400 JSON, `KnowledgeBaseNotFound`→404 JSON, 413→upload-limit JSON,
catch-all→500 JSON. `MAX_CONTENT_LENGTH` = `MAX_UPLOAD_MB` (100). The root `/` is
**unrouted → 404 by design**. `docs/API.md` is the user-facing reference (KEEP).

---

## 7. Entry points / run / restart

- **Units are the source of truth**: `ognex-backend.service`, `ognex-frontend.service`
  (SYSTEM scope). Check with `systemctl status ognex-backend ognex-frontend`.
  **Restarting = `sudo systemctl restart …` = USER ACTION ONLY. Never from an agent session.**
- **NEVER run a second backend (`run.py`) or vite while the units are up**: :5055/:5731 are
  occupied; Flask's `app.run` has **no port-in-use guard** (a second instance crashes or
  conflicts); vite `strictPort` fails loudly.
- **`dev.py`** (repo root, executable) is the cross-platform launcher for a FRESH machine:
  picks Python 3.11–3.13, creates `backend/.venv`, installs deps behind a sha256 marker
  (`.venv/requirements.sha256`), copies `.env.example`→`.env` if missing, ensures
  `node_modules`, starts `run.py` with `APP_DEBUG=false` (disables Flask's reloader — it
  forks a child that survives `terminate()`), prints the LAN address for phone install,
  runs `npm run dev`, and terminates the backend on exit.
  **GOTCHA — do not use dev.py on this box** (Gotcha 3): its `BACKEND_PORT=5000` is
  print-only and it never sets `VITE_BACKEND_PORT`, while the production `.env` binds
  `APP_PORT=5055` → backend on :5055 but vite proxies `/api` → :5000 (dead) = broken /api.
  The units set `VITE_BACKEND_PORT=5055` correctly.
- Manual start (per root README.md): `backend/.venv/bin/python run.py` (binds per .env:
  `127.0.0.1:5055` on this box) and `npm run dev` in `frontend/`.

---

## 8. Validate (gates)

There are **no test suites anywhere** — backend has no `tests/` (find-verified) and the
frontend has no test script. The validation surface is exactly two commands:

```bash
cd /home/weide/Desktop/ognex-rag/backend && .venv/bin/ruff check ognex   # exit 0 ✓ (2026-12-27, ruff 0.17.5)
cd /home/weide/Desktop/ognex-rag/frontend && npm run lint                # exit 0 ✓ (2026-12-27, tsc -b --noEmit)
```

Run both after any code change. (`.ruff_cache` self-gitignores; `tsconfig.tsbuildinfo` is
gitignored — neither dirties git.)

---

## 9. Configuration

**Precedence**: real environment → `backend/.env` (loaded via `load_dotenv` with
`override=False`, so the unit's `Environment=APP_DEBUG=false` wins) → code defaults.

`backend/.env` live values (non-secret keys only — `LLM_API_KEY` exists; its value is never
read or printed):

| Key | Value |
|---|---|
| `APP_NAME` / `APP_DEBUG` | `Ognex RAG` / `false` |
| `APP_HOST` / `APP_PORT` | `127.0.0.1` / **`5055`** |
| `MAX_UPLOAD_MB` | `100` |
| `LLM_BASE_URL` / `LLM_MODEL` | `http://127.0.0.1:5000` / `deepseek-v4.1-flash-1214:763b-a8b-a16b-fp8fp4-dsgx10-gb10` |
| `LLM_MAX_TOKENS` | `262144` |
| `EMBEDDING_PROVIDER` | `local` |
| `TOP_K_CONTEXTS` / `CHUNK_SIZES` | `3` / `500,250,150` |

Absent keys → code defaults (`config.py`): `LLM_TEMPERATURE=0.5`,
`LLM_CONTEXT_WINDOW=32768` (superseded at runtime by `runtime_settings.json`'s 1048576),
`LLM_REQUEST_TIMEOUT=600`, `EMBEDDING_DIM=1024`, `CHILD_CHUNK_OVERLAP_RATIO=0.05`,
`PARENT_CHUNK_SIZE=2400`, `PARENT_CHUNK_OVERLAP=25`, `MIN_PARENT_CHUNK_SIZE=64`,
`CHROMA_BATCH_SIZE=512`, `CHROMA_COLLECTION_PREFIX=kb`, `DB_TABLE_PREFIX=ognex`,
`DATA_DIR`/`LOG_DIR` → `backend/data`, `backend/logs`. Host default in code is `0.0.0.0`:5000
— production `.env` overrides to localhost:5055.

**UI layer**: `data/runtime_settings.json` (see §4) overrides `.env`'s LLM settings per
request; `PUT /settings` rewrites it. `endpoint_metadata.json` is the persisted model list
(**tracked** — Gotcha 5). `frontend/.env` is ABSENT (only `.env.example`,
`VITE_API_BASE_URL=` empty → the `/api` proxy path is used).

---

## 10. Data & runtime state — never hand-edit or delete

- `backend/data/` and `backend/logs/` are **gitignored** ("Runtime data (ignored; upload
  PDFs through the UI to rebuild)" — `.gitignore` comment). They are the **only copies** of
  the ingested KB (chroma + pickles + PDF + SQLite). **Never delete from an agent session**,
  even though a rebuild path exists via the UI.
- `chroma.sqlite3` is the collection source of truth (3 registered); orphan UUID dirs on
  disk are ignored by chroma (Gotcha 8).
- Pickle semantics: 5 files = 1 KB; `{kb}_metadata.pkl.gz` is written LAST and its existence
  is the ready marker.
- `logs/queries.csv` contains **user prompt text** — never copy contents into any
  README/report (row counts and dates are fine).
- `runtime_settings.json` saves are atomic; never hand-edit while the backend runs.

---

## 11. Gotchas

1. **Zero-auth public API** (§3). Chat, KB, history, and settings are all reachable
   unauthenticated at rag.ngweide.net. Report-only; the auth decision belongs to the user.
2. **LLM endpoint = llm-gateway ingress (:5000)**, which fronts llm-gateway (:5001) and the
   token-tracker fallback (:5002). If it is down, `/chat` streaming and `PUT /settings`
   validation both fail — symptoms look like ognex-rag bugs but aren't. **Model-id mismatch
   RESOLVED 2026-12-27**: `backend/.env` and `data/runtime_settings.json` now name
   `deepseek-v4.1-flash-1214:763b-a8b-a16b-fp8fp4-dsgx10-gb10`, which `GET :5000/v1/models`
   serves (15 models; the previous `deepseek-v4.1-flash:763b-a8b-a16b-mxfp4-sglang-gb10` is no
   longer offered). Never rewrite the user's runtime settings or llm-gateway/token-tracker
   `config.yaml*` files (user-active; a peer session may be editing).
3. **dev.py port mismatch on this box**: dev.py prints/assumes `BACKEND_PORT=5000` and
   never sets `VITE_BACKEND_PORT`; production `.env` binds `5055` → running dev.py here
   yields a backend on :5055 and a vite proxy pointed at dead :5000 (broken /api). The
   units are correct; don't "fix" dev.py to match unless the user asks.
4. **`:5000` port references in user-facing docs — FIXED 2026-12-27**: `README.md`,
   `docs/API.md`, `docs/ARCHITECTURE.md`, and `frontend/README.md` now document the app on
   `:5055` and describe `:5000` as the llm-gateway ingress. `frontend/.env.example` still
   shows the code-default `:5000` in comments (`vite.config.ts` falls back to `5000` when
   `VITE_BACKEND_PORT` is unset; production sets `5055`).
5. **`endpoint_metadata.json` is TRACKED and UI-rewritten**: any model fetch from the
   Settings modal (`persist=True`) rewrites it → can dirty the git tree. Precedent: commit
   `21d0460` "Update endpoint metadata definitions" is exactly such a commit. Don't revert
   UI rewrites; note the drift; never commit from an agent session.
6. **KB-count semantics**: 5 pickle files ≠ 5 KBs. One KB = one set of
   `{name}_*.pkl.gz`; the `_metadata.pkl.gz` file is the ready marker; health reports
   `knowledge_bases: 1` for the single live KB.
7. **The retriever loads only `{kb}_docstore.pkl.gz`** (no suffix). The `_medium_`/
   `_small_docstore.pkl.gz` copies written per granularity are **never read at query time**
   (kept so "collections stay self-contained and easy to delete" — vector_store.py comment).
   They also inflate the metadata byte count.
8. **3 orphan chroma UUID dirs** on disk (6 dirs, 3 registered collections). Chroma ignores
   unregistered dirs; harmless residue of `replace=True` re-ingests or failed attempts.
   Never delete by hand — a future chroma version could treat them differently; leave them.
9. **`clean_rag_context` is Singapore-statute-specific** (strips "Singapore Statutes
   Online" headers, `[123/2020]` markers, camelCase splits). Ingesting a non-statute PDF
   may produce mangled retrieved context.
10. **Embedding dimension mismatch**: ONNX = 384-dim, hashing fallback = 1024-dim
    (`EMBEDDING_DIM`). If ONNX ever fails and the process degrades, existing KBs can't be
    queried (dimension mismatch in chroma) — re-ingestion would be required. The fallback
    degrade is permanent per process.
11. **History budget magic formula**: `int((context_window − 4325 − 2500) × 2.5) − 500`
    characters (streamer_graph.py:187). Changing `context_window` in runtime settings
    shifts how much history is kept; the 2.5 chars-per-token factor is a heuristic, not a
    tokenizer.
12. **Session cache is in-process** — a backend restart drops unsaved chats (TTL 6h aside).
    Saved history (SQLite) survives.
13. **`npm run build` writes `frontend/dist/`** (gitignored; last built Nov 17 23:15 and
    UNUSED — the unit serves the vite dev server). Avoid building unless the user asks;
    nothing consumes dist/.
14. **`ognex-frontend` has `After=ognex-backend.service` but no `Wants=`** — ordering only.
    If the backend fails to start, the frontend still runs and will proxy /api to a dead
    port (vite returns 500-ish on proxied requests). Check both units together.
15. **No test suites; gates are exactly ruff + `tsc -b --noEmit`** (§8). A "tests pass"
    claim about this repo is meaningless — none exist.
16. **uvicorn is installed but unused** (run.py calls Flask's `app.run`); gunicorn is
    absent. Don't add a WSGI server without the user asking.
17. **Backend root `/` → 404 by design** (no root route registered). Use `/health`.
18. **`logs/queries.csv` holds user prompt text** — treat as content-bearing; never copy
    rows into reports.

---

## 12. Dead-looking-but-kept

| Item | Why it looks dead | Why it stays |
|---|---|---|
| `endpoint_metadata.json` (tracked, fetched_at Nov 18) | Stale timestamp; looks like leftover data | TRACKED runtime artifact; UI rewrites it legitimately (Gotcha 5) |
| `{kb}_medium_docstore.pkl.gz`, `{kb}_small_docstore.pkl.gz` | Never loaded at query time | Written per granularity by design (Gotcha 7); deleting them breaks the "self-contained collections" invariant + metadata bytes |
| 3 orphan chroma UUID dirs | Not registered in chroma.sqlite3 | Chroma ignores them; hand-deleting risks future-version surprises (Gotcha 8) |
| `uvicorn` in the venv | Nothing imports it | Installed dependency; removing is a user call (Gotcha 16) |
| `frontend/dist/` | Gitignored; unit runs the dev server | A build output the user may regenerate; never delete from agent sessions (Gotcha 13) |
| `.ruff_cache/`, `tsconfig.tsbuildinfo` | Tool caches | Self-gitignored; harmless |
| `lib/constants.ts` (38 B) | One-line file | **ALIVE** — `NO_RAG` mirror used by the frontend; an earlier "empty file" note was wrong |

---

## 13. History

- **Nov 17 19:29** — first launch: `runtime_settings.json` created (model detection).
- **Nov 17 19:52** — source tree in place (dev.py, docs/, frontend/, LICENSE, backend/).
- **Nov 17 21:48** — `.gitignore` written (data/logs ignored from the start).
- **Nov 17 23:15** — `frontend/dist/` built (later unused; unit serves dev server).
- **Nov 18 00:17** — commit `526d8c2` "chore: initial commit" (84 files); root README.md finalized.
- **Nov 18 09:23** — `endpoint_metadata.json` fetched from the tracker proxy (11 models).
- **Nov 22 11:20** — commit `21d0460` "Update endpoint metadata definitions" (HEAD) — a
  UI-rewrite committed by the user; the only post-initial change.
- **Dec 2 18:02–18:03** — last actual use: queries.csv write, node_timings + ognex.db writes
  (2 saved chats total).
- **Dec 4 12:19:08** — box booted; both units came up (NRestarts=0).
- **Dec 4 (this sweep)** — full verification + this README created. **No stray agent-related
  markdown existed; nothing merged or deleted.** No predecessor repo; ognex-harness and
  ognex-agent-terminal are unrelated codebases (name-siblings only).
- **Dec 5 17:21** — commit `987d24b` "Add agentic AI onboarding guide for the repository"
  (this file; HEAD).
- **Dec 27 10:51:46** — box booted; both units came up (NRestarts=0).
- **Dec 27 (this sweep)** — full re-verification of this file; model-id drift noted
  (Gotcha 2); stale code comments fixed in place (comments only, no behaviour change).
- **Dec 27 (later pass)** — model-id mismatch fixed: `backend/.env` and
  `data/runtime_settings.json` → `deepseek-v4.1-flash-1214:763b-a8b-a16b-fp8fp4-dsgx10-gb10`;
  `:5000` references corrected in the four user-facing docs (`:5055` app, `:5000`
  llm-gateway ingress); Gotcha 2 marked resolved, Gotcha 4 updated.

---

## 14. Rules for agents

1. **Never restart/start/stop `ognex-backend`/`ognex-frontend`** from an agent session —
   `sudo systemctl restart …` is a user action.
2. **Never run a second backend (`run.py`) or vite** while the units are up (:5055/:5731
   occupied; no port-in-use guard on Flask).
3. **Never read or print secret values**: `backend/.env` `LLM_API_KEY` (grep non-secret
   keys only); no other credential files exist in this repo. `runtime_settings.json`'s
   `api_key: "EMPTY"` is a placeholder and safe to reference.
4. **Never `PUT /settings` or `POST /models` against the live backend** — it rewrites
   `runtime_settings.json` / `endpoint_metadata.json` and can break the user's config.
   Probes are GET-only, health-only.
5. **Never hand-edit or delete `backend/data/`, `backend/logs/`, or `runtime_settings.json`** —
   they are the only copies of the KB and hold content-bearing logs (Gotcha 18).
6. **`endpoint_metadata.json` drift is normal** (UI fetches) — note it, don't revert it,
   don't commit it.
7. **No git mutations** (add/commit/push) and **no `npm run build`** unless the user asks.
8. **Keep both gates green**: `ruff check ognex` + `npm run lint` (tsc -b --noEmit).
9. **Don't rewrite the four user-facing docs** (`README.md`, `docs/API.md`,
   `docs/ARCHITECTURE.md`, `frontend/README.md`) to match this file; record drift here.
   Comments-only fixes to app code are fine; behaviour changes are not.
10. **LLM stack interdependency**: :5000 (llm-gateway ingress) down ⇒ chat + settings
    validation fail. Don't touch llm-gateway or token-tracker `config.yaml*` files
    (user-active; a peer session may be editing).
11. **Report-only findings** (zero-auth exposure, dev.py mismatch, doc staleness) go to the
    user; never "fix" security posture from an agent session.
12. When adding routes, keep `backend.py`'s error-handler pattern (OgnexError→JSON) and
    remember `docs/API.md` is the user's reference — don't contradict it silently.

---

## 15. Start-Here reading order

1. This file — live state, security, gotchas.
2. `docs/ARCHITECTURE.md` — the user's own deep dive (accurate; complements this).
3. `backend/ognex/backend.py` — the route map (442 lines, every endpoint).
4. `backend/ognex/langmodel/streamer_graph.py` — the pipeline + marker emission.
5. `backend/ognex/retriever/base.py` — retrieval algorithm (cosine/MMR/RRF/expansion).
6. `frontend/src/lib/richText.ts` + `frontend/src/lib/api.ts` — streaming protocol client side.
7. `docs/API.md` — route reference with request/response shapes.

---

## Verified live (2026-12-27)

- `systemctl list-unit-files` + `status` in **both scopes**: ognex-backend/ognex-frontend
  SYSTEM, enabled, active since boot 10:51:46, NRestarts=0, User=weide; PIDs 5529/5530
  (node 5798, esbuild child 5952).
- `ss -ltnp`: 127.0.0.1:5055 (python 5529), 0.0.0.0:5731 (node 5798), `*:5000` + `*:6000`
  (llm-gateway 2905 = ingress), 127.0.0.2:5001 (llm-gateway 2904), 0.0.0.0:5002 (python3 2604
  = token-tracker fallback); `/route-status` reports active llm-gateway.
- Probes: :5731/ → 200; :5055/ → 404; :5055/health → 200 JSON (model
  deepseek-v4.1-flash-1214:763b-a8b-a16b-fp8fp4-dsgx10-gb10, ctx 1048576, KBs 1);
  https://rag.ngweide.net/ → 200. `GET :5000/v1/models` → 200, 15 models, configured model
  present.
- `cloudflared config.yml:89-90` rag → localhost:5731 direct; no gateway entry for this app.
- `git log`/`status --short`/`ls-files`: 4 commits, HEAD e0d8f26 level with origin/main,
  tree DIRTY (uncommitted doc edits — see §2), 85 tracked files; no `.gitattributes`.
- SQLite read-only: ognex.db (2 chat rows, 0 tasks); chroma.sqlite3 (3 collections,
  2 segments each) vs 6 on-disk UUID dirs.
- Gates re-run: ruff exit 0 ("All checks passed!"), `npm run lint` exit 0.
- All 29 backend modules + frontend core read in full; `.env` inspected for non-secret keys
  only; no service state changed; comments + this README updated (no behaviour change).