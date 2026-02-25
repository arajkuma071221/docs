# LLM Compass — Codebase Guide (Current State)

> **Audience:** new contributors (engineers, data, product)  
> **Scope:** explain what each file does, how control flows, how to set up/run/test, and what’s implemented vs stubbed.

---

## 1) What this repo is

LLM Compass is a benchmark-driven LLM recommendation app.

Today the repo contains:

- **A DB layer** (PostgreSQL + pgvector) with SQLAlchemy models.
- **An “agentic core”** designed as a LangGraph workflow (validator → refiner → discovery → ranking → synthesis).
- **A Streamlit UI** that will eventually call the agent and render structured results.
- **Design docs** describing a future FastAPI + WebSocket API layer (`FASTAPI_DESIGN.md`).

**Important:** Several modules are currently scaffolds with `pass` placeholders. The structure is production-oriented, but some implementation is not yet complete.

---

## 2) High-level architecture

### 2.1 Runtime building blocks

1. **Database** (Postgres container in `docker-compose.yaml`)
   - Stores models, benchmarks, and benchmark scores.
   - Uses **pgvector** to store embeddings for semantic benchmark lookup.

2. **Agent workflow** (`src/llm_compass/agentic_core/`)
   - LangGraph StateGraph with nodes:
     - `validate_intent`
     - `refine_query`
     - `execute_discovery`
     - `execute_ranking`
     - `synthesize_answer`

3. **Streamlit UI** (`src/llm_compass/ui/`)
   - Collects constraints and a user query.
   - Intended to call the LangGraph and present results + traceability.

4. **API layer (planned)**
   - Documented in `FASTAPI_DESIGN.md`.
   - Not yet present in the code under `src/llm_compass/api/`.

---

## 3) Repository structure (what every file/folder is for)

### Top level

- `README.md`
  - Windows + Docker notes.
  - Primary “getting started” for Docker-based development.

- `requirements.txt`
  - Dependency list (Python 3.13 oriented) used outside editable installs.

- `pyproject.toml`
  - Package metadata for `llm-compass`.
  - Declares dependencies (FastAPI, Streamlit, SQLAlchemy, pgvector, LangGraph…).

- `Dockerfile`
  - Builds an image that installs the project in editable mode (`pip install -e .`).
  - Runs `python -m llm_compass.app` by default.

- `docker-compose.yaml`
  - Starts:
    - `postgres` (pgvector-enabled image)
    - `app` (Python container)
  - Sets `DATABASE_URL` and `PYTHONPATH=/app/src`.

- `docker-database-init.sql`
  - SQL executed automatically by Postgres on first init (if present in volume).
  - Typically used to create extensions, seed data, or configure DB.

- `FASTAPI_DESIGN.md`
  - Target design for an API layer (REST + WebSocket). Single source of truth for that future work.

- `product_requirements.md`, `PROJECT_FLOW.md`, `project_idea.md`
  - Product/engineering planning artifacts.

- `research/benchmark_sites.md`
  - Notes on benchmark sources.

---

### `src/llm_compass/` package

#### `src/llm_compass/__init__.py`
- Marks `llm_compass` as a package.

#### `src/llm_compass/config.py`
- Loads environment variables via `python-dotenv`.
- Defines configuration values such as:
  - `DATABASE_URL`
  - `OPENAI_API_KEY`
  - file paths for MVP sources

**Note:** The DB module currently reads `DATABASE_URL` directly from environment; `config.DATABASE_URL` is not wired into `data/database.py`.

#### `src/llm_compass/app.py`
- Current minimal entrypoint.
- Waits briefly (3 seconds) then runs `init_db()` to create tables.

**What it is *not* yet:**
- It does not run Streamlit.
- It does not run FastAPI.
- It does not execute the LangGraph workflow.

---

## 4) Data/Database layer (`src/llm_compass/data/`)

### 4.1 `data/database.py`

Responsibilities:
- Build SQLAlchemy `engine` from `DATABASE_URL` env var.
- Register pgvector type on connect (`register_vector`).
- Provide:
  - `SessionLocal` for session creation
  - `get_session()` generator helper
  - `init_db()` to create tables

Control-flow impact:
- This module is imported by `llm_compass/app.py` (for `init_db`).

Gotchas:
- If `DATABASE_URL` is not set, this module raises immediately.
- In Docker Compose, `DATABASE_URL` is provided for the `app` service.

### 4.2 `data/models.py`

Defines the database schema (SQLAlchemy ORM):

- `BenchmarkDictionary`
  - Semantic definition of a benchmark.
  - Includes `description_embedding: Vector(EMBED_DIM)` for vector search.

- `LLMMetadata`
  - Static model properties used for filtering and ranking.

- `BenchmarkScore`
  - Links a model to a benchmark with a numeric score plus provenance.

Key design details:
- Uses Postgres `ARRAY` columns for modalities/categories.
- Uses `UniqueConstraint` to avoid duplication.

### 4.3 `data/ingestion.py`

Intended responsibilities:
- Manual ingestion from CSV (`import_manual_csv`) (Req 1.1.B)
- Scheduled ingestion (`run_scheduled_aggregation`) (Req 1.1.A)

Current status:
- Functions are scaffolds containing `pass`.

### 4.4 `data/normalizer.py`

Intended responsibility:
- “Write-time normalization” of raw entity strings (models, benchmarks) using a cheap LLM.

Current status:
- Scaffold (`pass`).

---

## 5) Agentic core (`src/llm_compass/agentic_core/`)

### 5.1 The agent state (`agentic_core/state.py`)

`AgentState` is a `TypedDict` that defines what flows through the graph:

- Inputs:
  - `user_query: str`
  - `constraints: Dict[str, Any]`

- Clarification control:
  - `clarification_needed: bool`
  - `clarification_question: Optional[str]`

- Intermediate artifacts:
  - `predicted_io_ratio: Dict[str, float]`
  - `search_queries: List[str]`

- Outputs:
  - `ranked_results: Dict[str, List[Any]]`
  - `final_response: Optional[Dict]`

- Traceability:
  - `logs: List[str]` aggregated via `operator.add`

Why this matters:
- LangGraph uses this schema to validate node inputs/outputs.
- UI/API layers should treat it as the internal “agent execution contract”.

### 5.2 The LangGraph assembly (`agentic_core/graph.py`)

`build_graph()` constructs a LangGraph `StateGraph(AgentState)`:

Nodes added:
- `validator` → `validate_intent`
- `refiner` → `refine_query`
- `discovery` → `execute_discovery`
- `ranking` → `execute_ranking`
- `synthesis` → `synthesize_answer`

Edges:
- Entry point: `validator`
- Conditional edge:
  - If `clarification_needed == True` → `END`
  - Else → `refiner`
- Then linear:
  - `refiner` → `discovery` → `ranking` → `synthesis` → `END`

Interpretation:
- The validator can end the run early if it needs clarification; otherwise the full toolchain runs.

### 5.3 Node implementations (`agentic_core/nodes.py`)

Each function is a “node” in the LangGraph workflow.

Nodes (intended behavior):

1. `validate_intent(state)`
   - Determine if the user query is specific enough.
   - If vague, set:
     - `clarification_needed=True`
     - `clarification_question=...`

2. `refine_query(state)`
   - Create search queries.
   - Predict I/O ratio.

3. `execute_discovery(state)`
   - Call tool `find_relevant_benchmarks`.

4. `execute_ranking(state)`
   - Call tool `retrieve_and_rank_models`.

5. `synthesize_answer(state)`
   - Produce the final structured response for UI consumption.

Current status:
- All node functions are scaffolds (`pass`).

### 5.4 Tools (`agentic_core/tools.py`)

Intended core “capability” functions:

- `find_relevant_benchmarks(queries, session)`
  - Semantic search against `BenchmarkDictionary` using embeddings and vector distance.

- `retrieve_and_rank_models(benchmark_ids, constraints, io_ratio, session)`
  - Filter models.
  - Fetch benchmark scores.
  - Apply “bridge model offset logic”.
  - Compute blended cost/perf indices.
  - Return ranked lists.

Current status:
- Tools are scaffolds (`pass`).

---

## 6) Streamlit UI (`src/llm_compass/ui/`)

### 6.1 Entry (`ui/app.py`)

Intended flow:
1. Render sidebar constraints.
2. Render two main columns:
   - Chat area
   - Trace area
3. On user chat input:
   - Build graph (`build_graph()`)
   - Execute graph with initial state
   - Store results in Streamlit session state
4. Render tables when results present.

Current status:
- UI file is a scaffold; it references imports like `from src.ui.components ...` which may need alignment with actual package paths (`llm_compass.ui...`) depending on how you run Streamlit.

### 6.2 Components

- `ui/components/sidebar.py`
  - Renders constraint widgets.
  - Currently returns placeholder dict with `...`.

- `ui/components/chat.py`
  - Renders chat history.
  - Can render “structured JSON response” with summary + recommendation cards.

- `ui/components/tables.py`
  - Renders a comparison table via `pandas.DataFrame` and `st.dataframe`.

- `ui/components/traceability.py`
  - Renders trace logs in an expander.

---

## 7) Tests (`tests/`)

- `tests/conftest.py`
  - Provides a `session` fixture using in-memory SQLite.
  - Creates tables from `llm_compass.data.models.Base`.

- `tests/test_core/test_graph_flow.py`
  - Placeholder tests for graph flow.

- `tests/test_core/test_tools.py`, `tests/test_data/*`
  - Present in tree but not included in the excerpt above; use these as the basis for validating ingestion/model queries.

**Note:** The DB schema uses pgvector and Postgres-specific types. SQLite tests may not cover vector columns or ARRAY columns realistically.

---

## 8) Control flow walkthroughs

### 8.1 “DB init” path (current Docker default)

When you run Docker Compose, the `app` container runs:

- `python -m llm_compass.app`
  - imports `init_db` from `data/database.py`
  - sleeps 3 seconds
  - creates tables (`Base.metadata.create_all(engine)`)

This is primarily a “bring the system up” step.

### 8.2 Intended “agent query” path (not fully wired yet)

**Goal:** UI (or API) constructs an `AgentState`, runs the graph, then renders the returned `final_response`.

Conceptually:

1. UI collects:
   - `user_query`
   - `constraints`

2. UI creates initial state:
   - `clarification_needed=False`
   - `logs=[]`
   - other fields empty

3. UI calls:
   - `graph = build_graph()`
   - `result_state = graph.invoke(initial_state)`

4. UI:
   - if `clarification_needed=True`, show `clarification_question`
   - else show `final_response` + ranking tables

### 8.3 Intended “benchmark discovery” path

1. `refine_query` produces search queries.
2. `execute_discovery` calls `find_relevant_benchmarks(queries, session)`.
3. Tool searches `BenchmarkDictionary.description_embedding` via pgvector.

### 8.4 Intended “ranking” path

1. `execute_ranking` filters `LLMMetadata` by constraints.
2. Join or query `BenchmarkScore` for relevant benchmarks.
3. Produce “Top Performance / Balanced / Budget” lists.

---

## 9) Setup & execution

### 9.1 Prerequisites

- Python **3.13** (as declared in `pyproject.toml`)
- Docker Desktop (recommended for Postgres + pgvector)

### 9.2 Running with Docker (recommended)

This matches `README.md`.

- Build and start:
  - `docker-compose up --build`

What you should see:
- Postgres becomes healthy.
- App container runs `llm_compass.app`, and tables are created.

Stop:
- `docker-compose down`

Fresh start (delete volumes):
- `docker-compose down -v`

### 9.3 Running locally (without Docker)

You need a Postgres instance with pgvector available.

Environment variables (minimum):
- `DATABASE_URL` (example for local Postgres):
  - `postgresql+psycopg://USER:PASSWORD@localhost:5432/DBNAME`

Then:
- Install:
  - `pip install -e .`
- Initialize DB tables:
  - `python -m llm_compass.app`

### 9.4 Running Streamlit UI (current scaffolding)

The UI is not fully wired yet, but typical usage would be:

- `streamlit run src/llm_compass/ui/app.py`

If you hit import errors, align imports to package form (e.g., `from llm_compass.ui.components import ...`) and ensure `PYTHONPATH` includes `src/`.

---

## 10) Configuration

### 10.1 Environment variables

- `DATABASE_URL`
  - Required by `data/database.py` (raises if missing).

- `OPENAI_API_KEY`
  - Referenced in `config.py`. Intended for name normalization + possibly embeddings.

### 10.2 Where config is read

- DB: `os.getenv("DATABASE_URL")` inside `data/database.py`
- Other settings: `config.py` uses `.env` via `load_dotenv()`

Recommendation (future cleanup):
- Centralize all settings in `config.py` (Pydantic settings) and import from there.

---

## 11) What’s implemented vs TODO

### Implemented (usable now)
- Dockerized Postgres + pgvector startup (`docker-compose.yaml`)
- SQLAlchemy schema (`data/models.py`)
- DB initialization (`data/database.py`, `llm_compass/app.py`)
- Streamlit UI components: partial rendering helpers
- LangGraph graph structure (`agentic_core/graph.py`)

### Scaffolds / not yet implemented
- LangGraph node bodies (`agentic_core/nodes.py`)
- Tool implementations (`agentic_core/tools.py`)
- Ingestion (`data/ingestion.py`)
- Name normalization (`data/normalizer.py`)
- Streamlit end-to-end wiring (`ui/app.py`)
- FastAPI API layer (`src/llm_compass/api/`), though design exists in `FASTAPI_DESIGN.md`

---

## 12) Contributor “next steps” map

If you are implementing functionality, the usual order is:

1. **Implement ingestion** (`data/ingestion.py`)
   - Get benchmark/model/score data into DB.

2. **Implement benchmark discovery** (`agentic_core/tools.py`)
   - Vector search in `BenchmarkDictionary`.

3. **Implement ranking** (`agentic_core/tools.py`)
   - Constraint filtering + scoring.

4. **Implement LangGraph nodes** (`agentic_core/nodes.py`)
   - Call tools and populate `AgentState`.

5. **Wire UI** (`ui/app.py`)
   - Execute graph and render.

6. **Add API layer** (per `FASTAPI_DESIGN.md`)

---

## 13) Quick reference: “what runs what”

- `docker-compose.yaml` → runs container `app` → `python -m llm_compass.app` → `init_db()`
- `Streamlit` (manual) → `ui/app.py` → `build_graph()` → graph nodes/tools (currently stubbed)
- `LangGraph` graph definition → `agentic_core/graph.py`
- ORM schema → `data/models.py`

---

## 14) Appendix: planned FastAPI layer

See `FASTAPI_DESIGN.md` for:
- REST endpoints (`/api/v1/query`, `/models`, `/benchmarks`, `/sessions`)
- WebSocket trace endpoint (`/ws/trace/{session_id}`)
- Pydantic schemas for request/response contracts

That design is not yet implemented in code, but is intended to replace/complement Streamlit.
