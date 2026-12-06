# Code X-Ray - NumPy-ML Machine Learning Algorithm Source Inspector & Interactive Learning Platform

![Code X-Ray interface overview](docs/hero.jpg)

<video src="docs/demo.mp4" poster="docs/demo-poster.jpg" controls preload="metadata" width="800"></video>

> **Demo walkthrough** (recorded by Xia Qiansi) - a quick tour of the platform's search and learning features. If the inline player does not load, [watch the video on Google Drive](https://drive.google.com/file/d/1-cZECVoulUr_NB-TyWBe0UffgOAlPSkI/view?usp=drivesdk).

Code X-Ray is an interactive platform that turns the NumPy-ML machine learning library into something you can **search, inspect, and learn from**. Instead of reading source files one by one, you describe what you need in natural language ("bandits", "reinforcement learning", "logistic regression") and the system locates the relevant module and algorithm, then opens a structured learning view for it.

It is built as a **two-stage retrieval pipeline**. Step 1 searches across the whole repository to find the module that fits your query; step 2 carries the same query into that module and retrieves the specific algorithm classes and functions inside it. Both stages fuse keyword matching with semantic similarity, and results are ranked and shown with transparent scores rather than a black-box answer.

Once an algorithm is found, the **Learn page** turns its real indexed source into study material: math cards backed by actual parameters and documentation, a step-by-step learning path, related functions, a static call graph, side-by-side algorithm comparison, source-based complexity evidence, AST-generated self-check questions, and similar-algorithm recommendations. A relevance-bubble visualization on the Browse page makes the relation between your query and the returned code immediately visible.

The project bundles a **React + TypeScript frontend**, a **FastAPI backend**, a pre-indexed **SQLite demo database**, an evaluation suite (Hit@K, MRR, latency, ablation studies), and maintenance scripts for re-embedding and schema migration. After cloning there is no need to install MySQL or re-import NumPy-ML data — the site runs out of the box.

## Project Structure

```text
Code-X-ray_Numpy-ml/
├── backend/
│   ├── app.py                # FastAPI assembly; all /api/* endpoints and static-site serving
│   ├── db.py                 # DB connection + schema creation (SQLite and MySQL)
│   ├── parser.py             # Source parsing, class/function chunk splitting, embeddings
│   ├── index_pipeline.py     # Import and index NumPy-ML repositories
│   ├── retrieval.py          # Hybrid keyword + semantic retrieval (3.1 / 3.2)
│   ├── embedding_index.py    # Embedding model identity and dimension checks
│   ├── learn.py              # Learn data: cards, compare, path, call graph, related functions
│   ├── quiz.py               # AST-based self-check question generation
│   └── __init__.py           # Package marker documenting module responsibilities
├── frontend/
│   ├── src/                  # React + TypeScript + Vite source
│   │   ├── pages/            # Home page
│   │   ├── sections/         # Browse and Learn UI sections
│   │   ├── components/       # Shared UI components
│   │   └── data/             # API client, error mapping, discovery and progress state
│   ├── dist/                 # Built website, served directly by FastAPI
│   ├── legacy-index.html     # Legacy single-file fallback when the build is missing
│   └── package.json          # Frontend dependencies and npm scripts
├── data/
│   ├── code_x_ray.sqlite3    # Pre-indexed demo database (ready to run after clone)
│   └── learn_content.json    # Curated learning content
├── scripts/
│   ├── deploy.sh             # First-time install + start
│   ├── run.sh                # Daily start after installation
│   ├── export_db.sh          # Export the database to a SQL dump
│   ├── reembed_all.py        # Back up and atomically rebuild all vectors with a pinned model
│   ├── reembed_modules.py    # Legacy entry point for a full index rebuild
│   ├── sweep_class_weight.py # Fusion-weight grid search for class retrieval
│   ├── test_demo.py          # End-to-end chain verification (index -> retrieval -> citation)
│   └── migrations/           # One-off database schema and data migration scripts
├── tests/                    # Unit, API, evaluation and browser regression tests
├── sample/sample_code.py     # Sample input for the paste-code flow
├── Dockerfile                # Container deployment entry point
├── requirements.txt          # Python backend dependencies
├── .env.example              # Configuration template (copy to .env)
├── README.md
└── CONTRIBUTING.md
```

## Dependencies

### Backend (Python)

Exact versions are pinned in `requirements.txt` and installed automatically by `scripts/deploy.sh`:

| Package | Version | Role |
|---|---|---|
| `fastapi` | 0.141.1 | HTTP API framework |
| `uvicorn[standard]` | 0.52.4 | ASGI server |
| `pydantic` | 2.13.5 | Request validation and serialization |
| `PyMySQL` | 1.2.0 | MySQL driver (only used when `DB_BACKEND=mysql`) |
| `numpy` | 1.26.4 | Numerical computation and vector similarity |
| `sentence-transformers` | 6.0.1 | Local semantic embedding model |
| `transformers` | 5.17.0 | Transformer model runtime |
| `torch` | 2.6.0 | Tensor backend for the embedding model |

No separate MySQL server, Redis, or message queue is required: the default deployment uses the bundled SQLite database and reads it directly.

### Frontend (Node.js, only needed to edit or rebuild the UI)

Dependencies and scripts live in `frontend/package.json`, with exact versions locked in `frontend/package-lock.json`. Main stack:

- React 19, React DOM 19, React Router 7
- Vite 7 (dev server and build), TypeScript 5.9
- Tailwind CSS 3.4 with Radix UI primitives and lucide-react icons
- Developer utilities: ESLint 9, PostCSS, Autoprefixer

Installing frontend dependencies (`npm ci`) and building (`npm run build`) are only necessary when changing frontend source. Running the site uses the committed build in `frontend/dist/` and needs no Node.js.

### Database schema

The schema is defined in code in `backend/db.py` (`init_db()`), for both backends; no separate `.sql` schema file is needed to create tables. It contains five business tables plus one embedding-metadata table:

- `projects` - indexed source projects
- `modules` - module name, family, task, README text, aliases and README embedding
- `code_files` - source files with their project/module links
- `algorithms` - algorithm classes: metadata, source code, line range, call/reference edges, embeddings
- `functions` - member and standalone functions linked to their class/file
- `embedding_index` - pinned model name, revision and dimensions used for the stored vectors

The pre-built SQLite file `data/code_x_ray.sqlite3` already contains this schema and indexed data. Historical one-off migrations are kept under `scripts/migrations/`.

## One-Command Local Run

Requirements:

- Python 3.10 or newer
- Internet access is needed for the first dependency install and the first semantic retrieval
- Node.js is only needed when modifying the frontend; running the site does not require Node.js

```bash
git clone https://github.com/Cissy4mA/Code-X-ray_Numpy-ml.git
cd Code-X-ray_Numpy-ml
cp .env.example .env
bash scripts/deploy.sh
```

After starting, visit:

```text
http://127.0.0.1:8000
```

To start again later:

```bash
bash scripts/run.sh
```

The repo ships a SQLite semantic index, so the deploy script skips re-importing. Querying and indexing both use a fixed version of `sentence-transformers/all-MiniLM-L6-v2` (384 dimensions). The first run needs the model files; if a complete local cache exists it can load offline, otherwise it will download them.

### Semantic Model and Index Migration

`.env` uses `EMBEDDING_BACKEND=local`; see `.env.example` for the model name and version. Once `local` is set explicitly, the presence of an API key will not switch to the API. Module retrieval uses RRF fusion of keyword and semantic ranks; algorithm retrieval uses 0.2 keyword / 0.8 semantic weights by default and no longer falls back to hash demo weights just because the DB is SQLite.

When changing the model or migrating from an old hash index, a full rebuild is required - updating only module vectors is not enough:

```bash
set -a
source .env
set +a
.venv/bin/python scripts/reembed_all.py
```

The script only supports SQLite. It first saves a backup in `backups/` next to the database, then updates all vectors for modules, algorithm classes, and functions/methods in a single transaction. Any failure rolls back, leaving no mixed-model index; source code, parameters, and other raw data remain unchanged. DB writes are locked during migration, so pause admin-side import operations. The old entry point `scripts/reembed_modules.py` also performs a full migration.

The DB's `embedding_index` table records the model, pinned version, and dimensions. If the query config does not match, or an old DB has no model record, the search endpoint returns 503 with a rebuild hint rather than silently using wrong vectors. After editing `.env` or backend code, or completing a migration, stop the old process and start again with `bash scripts/run.sh`; a running process does not reload config automatically. MySQL is not covered by this migration script or the model identity check.

Enabling the real model does not mean retrieval accuracy has been validated. Chinese alias matching is still retained; Chinese natural-language retrieval needs separate evaluation, and complete cross-language semantic capability should not be claimed on that basis.

## Frontend Development

First start the backend from the repo root:

```bash
bash scripts/run.sh
```

Then open another terminal:

```bash
cd frontend
npm ci
npm run dev
```

Dev page URL:

```text
http://127.0.0.1:3000
```

Vite proxies `/api` to `http://127.0.0.1:8000`.

After edits, build the production page:

```bash
cd frontend
npm run build
```

The build output goes directly into `frontend/dist/`; afterwards only FastAPI needs to run, and the frontend and API share the same domain.

## Docker / Public Deployment

Validate the container locally:

```bash
docker build -t code-x-ray .
docker run --rm -p 8000:8000 code-x-ray
```

Then visit `http://127.0.0.1:8000`.

Cloud platforms that support Dockerfiles can deploy directly from this repo. The service startup command is already compatible with the platform-provided `PORT` environment variable.

Recommended for production:

```env
DB_BACKEND=sqlite
SQLITE_PATH=data/code_x_ray.sqlite3
ENABLE_ADMIN_API=0
```

`ENABLE_ADMIN_API=0` disables the DB reset, re-import, debug, and evaluation endpoints, preventing public users from operating on the DB or triggering heavy tasks. Normal search, module browsing, learning pages, and health checks are unaffected.

If the platform uses an ephemeral filesystem, the bundled SQLite data still works for read-only demos; if users will later be allowed to import repos and persist data, switch to a persistent disk or managed database.

## Site Retrieval Flow

The site is named **Code-X-Ray**, full title *Code-X-Ray - A Machine Learning Code Retrieval and Learning Platform for NumPy-ML*.

The home page shows the Code-X-Ray brand and the ML Code Retrieval & Learning title over an optimized background image. The title, platform description, and search bar use an adaptive vertical layout; long queries scroll inside the input box without covering the submit button.

The Browse page offers two sequential steps, not two side-by-side methods:

1. **Step 1 - Find a module**: search the entire repo by algorithm name, topic, or task description, and read the matched module's README.
2. **Step 2 - Find an algorithm**: after selecting a module, the original query is carried over to search algorithm classes within that module; you can refine the query and then open the Learn page.

Home-page search also starts with module location. No global algorithm search runs until a module is selected; algorithms not in the repo are flagged at step 1 and drilling down stops.

## Learning Page

- **Math Card**: shows curated math cards with real indexed tags, parameters, docs, and source; when there are no cards no extra empty-state hint is shown, and on API failure the error and applicable retry control are still shown.
- **Path**: generates a four-step reading suggestion for the current algorithm, with progress check-off, reset, and switching between algorithms in the same module. Progress is saved only in the current browser; the module list is sorted by name and does not imply prerequisite or difficulty order.
- **Related Functions**: shows the member functions actually indexed for the current algorithm; no similarity scores are generated.
- **Call Graph**: reads the static call graph, showing only resolvable indexed edges and listing unresolved symbols separately; it is not runtime tracing.
- **Compare**: pick another algorithm in the same module and compare real indexed fields.
- **Complexity**: shows AST structural evidence and indexed heuristic metrics; source scores are not presented as Big-O.
- **Self-check**: the backend parses the current algorithm's Python AST and builds up to 12 reading self-check questions from real parameters and defaults, loop objects, branch behavior, assignments, call arguments, comprehensions, return expressions, and math metadata. The `quiz` field of `/api/learn/algorithm` returns question text, answer, question type, and source line numbers; the frontend shows only the questions returned for the current object, without regex or fixed-five-question substitutes. With no source, only existing metadata is used; if information is insufficient an empty state is shown, implementation details are never fabricated, and no generative model or auto-grading is involved.
- **Recommend**: the 8th learning card. Following main's renderRec, it queries `/api/search` top 10 using the current algorithm's entity, task, and first four math_methods, excludes itself, deduplicates, and ranks by main's recommendationScore (fused + same source directory / algorithm family / task / math-method overlap), showing the top 6 with the same per-item reasons as main; clicking "Study xx" opens the target algorithm's math card. The semantic score is shown separately and not confused with the final ranking score.

Step 2 of Browse also shows a relevance bubble field: following main's `renderBubbles`, `.bubble` and `.bubble-field`, normalized by `fused / max(fused)`, with diameter `62 + 74 x ratio` pixels. Bubbles move freely in an absolutely positioned field, with boundary bounce, pairwise collision separation, and hover avoidance; on hover or keyboard focus they pause drifting and enlarge 1.1x, and clicking jumps to and focuses the matching result card. On narrow screens or with many results the field height grows automatically, and reduced-motion is supported.

Cards do not auto-rotate by default, to avoid switching while reading. Retrieval relevance shows only backend ranking scores, not probability of correctness.

Returning from Learn to Browse restores the query, module, and results from this site visit. Standalone functions are shown alongside algorithm classes, and result cards keep the three retrieval scores and source. On a temporary API failure you can click Retry directly.

## API Reference

| Method | Path | Description |
|---|---|---|
| GET | `/api/stats` | Database statistics |
| GET | `/api/modules` | Module list and READMEs |
| POST | `/api/modules/search` | Module retrieval |
| POST | `/api/search` | Algorithm hybrid retrieval |
| GET | `/api/learn/card` | Math principle cards |
| GET | `/api/learn/algorithm` | Real algorithm details and source-structure evidence by module, algorithm, path |
| GET | `/api/learn/compare` | Algorithm comparison |
| GET | `/api/learn/path` | Reading path and module list by module, algorithm, path |
| GET | `/api/learn/call_graph` | Call relationship graph |
| GET | `/api/smoke` | Database smoke check |

The following endpoints are controlled by `ENABLE_ADMIN_API`:

- `/api/reset`
- `/api/index`
- `/api/index_repo`
- `/api/debug/*`
- `/api/eval*`

## Database Choice

Use the bundled SQLite by default:

```env
DB_BACKEND=sqlite
SQLITE_PATH=data/code_x_ray.sqlite3
```

To switch to MySQL:

```env
DB_BACKEND=mysql
MYSQL_HOST=127.0.0.1
MYSQL_USER=root
MYSQL_PASSWORD=
MYSQL_PORT=3306
MYSQL_DB=code_x_ray
```

## Source and Script Inventory

Everything needed to run, regenerate and verify the project is committed to this repository - there are no external source files or untracked local scripts. The complete inventory:

- **Database structure and data**: schema in `backend/db.py`; the pre-indexed dataset in `data/code_x_ray.sqlite3`; curated learn content in `data/learn_content.json`; one-off historical migrations in `scripts/migrations/` (v3 class/function split, README backfill, non-algorithm cleanup, DB rename/drop).
- **Backend logic**: `backend/app.py`, `db.py`, `parser.py`, `index_pipeline.py`, `retrieval.py`, `embedding_index.py`, `learn.py`, `quiz.py`.
- **Frontend**: full React/TypeScript source under `frontend/src/` (pages, sections, components, data helpers, styles), config files, `frontend/package.json` + lockfile, the committed production build in `frontend/dist/`, and `frontend/legacy-index.html` as a fallback.
- **Data generation / indexing scripts**: `backend/index_pipeline.py` (import and index NumPy-ML), `scripts/reembed_all.py` and `scripts/reembed_modules.py` (rebuild embeddings), `scripts/sweep_class_weight.py` (retrieval weight search), `scripts/test_demo.py` (end-to-end pipeline check), `scripts/export_db.sh` (DB export).
- **Evaluation and tests**: `tests/eval_test.py` (benchmarks + ablation), `tests/test_third_part.py` (3.1 -> 3.2 flow), `tests/staged_vs_global.py` (two-stage comparison), `tests/test_learn_api.py`, `tests/test_quiz.py`, `tests/test_embedding_index.py`, `tests/test_semantic_search.py`, `tests/test_frontend.cjs`, `tests/test_browser.cjs`, `tests/test_api_display.cjs`, `tests/test_discovery_browser.cjs`, `tests/test_live_requirements.cjs`, and `tests/main_recommendation_reference.cjs`.

Sample input for the paste-code flow is in `sample/sample_code.py`. Private progress notes and local reports are intentionally kept outside the repository.

## Pre-submit Checks

```bash
cd frontend
npm run build
cd ..
python -m pytest
```

The learning-endpoint regression tests do not need to download the semantic model:

```bash
python -m unittest discover -s tests -p 'test_learn_api.py' -v
cd frontend && npm run test:learning
```

If `playwright-core` and Chrome are available, you can run browser regressions after starting the site:

```bash
node tests/test_browser.cjs
node tests/test_api_display.cjs
```

`PLAYWRIGHT_MODULE` sets the Playwright module location, `CHROME_PATH` the Chrome executable, and `TEST_BASE_URL` the site address (default `http://127.0.0.1:8000`). Tests use isolated browser contexts and cover two-stage retrieval, standalone functions, progress, retry, back/forward, and four screen widths.

`test_api_display.cjs` additionally checks module match reasons, comparison-table math descriptions and references, missing values, and API error classification. Error responses and comparison field samples are simulated only in the test browser, never written to the DB.

`tests/test_discovery_browser.cjs` uses mocked APIs to check bubble size, hover pause and enlarge, jump-and-focus, responsive bounds, recommendation request/dedup/switching, and that different sources generate different self-check questions. First run `npm run build` and `npm run preview -- --host 127.0.0.1 --port 4173` in `frontend`, then run `node tests/test_discovery_browser.cjs` from the project root. It also supports `PLAYWRIGHT_MODULE` and `CHROME_PATH`; its `TEST_BASE_URL` defaults to `http://127.0.0.1:4173`; no DB or semantic model is needed.

Unit tests for vector migration and model identity checks need no model download and do not modify the real DB:

```bash
python -m unittest discover -s tests -p 'test_embedding_index.py' -v
```

`hash` is for demo only, not a semantic model; the full production migration script rejects this config.

With a complete model cache and a completed semantic index migration, you can run the real-model two-stage endpoint smoke test (using a DB copy):

```bash
set -a; source .env; set +a
RUN_SEMANTIC_TESTS=1 HF_HUB_OFFLINE=1 TRANSFORMERS_OFFLINE=1 \
  .venv/bin/python -m unittest discover -s tests -p 'test_semantic_search.py' -v
```

These are functional regression cases, not retrieval-accuracy evaluation on an independent test set.

You should also start the site at least once and check:

- Home, Browse, and Learn pages can be switched
- The GitHub icon links to this repo
- Module search and algorithm search return data
- `Open the Learn Page` enters the learning page for the selected algorithm
