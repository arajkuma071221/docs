# Design Choice — Streamlit-only vs FastAPI (+ WebSocket) for LLM Compass

> **Scope:** Decide whether the project should (A) keep a **Streamlit-first** architecture and call the agent/LLMs directly, or (B) introduce a **FastAPI service layer** as described in FASTAPI_DESIGN.md.  
> **Inputs referenced:** current implementation notes in CODEBASE_GUIDE.md and the target API spec in FASTAPI_DESIGN.md.

---

## 1) Current situation (from CODEBASE_GUIDE.md)

### What exists now
- **DB layer** (`src/llm_compass/data/*`) is real and usable.
- **LangGraph scaffold** exists (`src/llm_compass/agentic_core/*`), but node/tool bodies are largely `pass`.
- **Streamlit UI** exists (`src/llm_compass/ui/*`) but is partially scaffolded; it’s intended to call `build_graph()` and render `final_response`.

### What runs today
- Docker Compose runs `python -m llm_compass.app`, which mainly calls `init_db()`.

**Implication:** The architecture is not yet “locked”. You can still choose a Streamlit-only product or pivot to an API-first product without large migration cost—*but you should decide early* because it affects how you structure sessions, trace streaming, and authentication.

---

## 2) The two viable architecture options

### Option A — Streamlit-only (UI directly calls agent + DB)
**How it works**
- Streamlit handles:
  - user auth (if any)
  - sessions (in `st.session_state`)
  - calling `build_graph().invoke(state)`
  - reading/writing to DB (direct SQLAlchemy session)
  - rendering trace logs + tables

**Shape**
```
Browser  →  Streamlit server
             ↳ LangGraph nodes/tools
             ↳ DB (Postgres+pgvector)
             ↳ External LLM providers
```

---

### Option B — FastAPI service + Streamlit/React as client (per FASTAPI_DESIGN.md)
**How it works**
- FastAPI becomes the backend “source of truth”:
  - REST endpoints for `/query`, `/models`, `/benchmarks`, `/sessions`
  - API key auth (MVP)
  - WebSocket `/ws/trace/{session_id}` for live trace streaming
  - central session store (in-memory/Redis) for clarification flows
- Streamlit becomes either:
  - a thin client consuming the API, or
  - deprecated later in favor of React/Next.js

**Shape**
```
Browser/Client → FastAPI
                 ↳ LangGraph nodes/tools
                 ↳ DB
                 ↳ External LLM providers
                 ↳ WebSocket trace
```

---

## 3) Do we “need” FastAPI?

### You do *not* need FastAPI if:
- The product is **internal-only** or used by a small number of users.
- You’re fine with **Streamlit being the primary UI** long-term.
- You don’t need multi-client support (mobile/React/CLI) soon.
- You can accept Streamlit’s operational model (single app server; state mostly managed in-process).
- “Traceability streaming” can be simple (update UI after each step) rather than a formal WS contract.

### You *do* need (or strongly benefit from) FastAPI if:
- You want to support **multiple clients** (React, mobile, other teams).
- You need **stable, versioned contracts** (OpenAPI, typed DTOs) and clear separation of concerns.
- You need **real-time trace streaming** in a robust way (`/ws/trace/...`).
- You need **authz boundaries** (admin ingestion endpoints vs user query endpoints).
- You want **horizontal scaling** and stateless HTTP semantics.
- You want to run the “agent” as a backend service independent of UI releases.

---

## 4) Concrete trade-offs (for this codebase)

### 4.1 Delivery speed (MVP)
- **Streamlit-only wins** for fastest iteration: one process, no API modeling, fewer moving parts.
- FastAPI adds “surface area”: schemas, routers, deps/auth, session store, WS.

**For current repo status:** Since nodes/tools are stubbed, a Streamlit-only MVP is the quickest route to validate the agent logic end-to-end.

### 4.2 Correctness and testability
- **FastAPI wins** in the long run:
  - consistent request/response schemas (Pydantic models)
  - easier integration tests against endpoints
  - less coupling between UI and agent internals
- Streamlit tends to accumulate “glue logic” in the UI layer and is harder to test as a backend.

### 4.3 Session + Clarification flow
Your LangGraph flow includes an early exit when `clarification_needed=True`.

- **Streamlit-only:** easiest—store previous state in `st.session_state` and re-run when user replies.
- **FastAPI:** needs server-side session persistence (in-memory dict MVP → Redis prod), exactly as FASTAPI_DESIGN.md proposes.

### 4.4 Real-time traceability (“thought process”)
- **Streamlit-only:** you can render incremental status updates, but true push streaming is awkward (Streamlit rerun model).
- **FastAPI + WS:** best match for FASTAPI_DESIGN.md requirement: a proper `/ws/trace/{session_id}` stream.

### 4.5 Security boundaries (admin ingestion)
- With **Streamlit-only**, admin ingestion is just “who can open the page” (weak boundary unless you add auth).
- With **FastAPI**, you can enforce API key auth per route group (`/api/v1/admin/**`).

### 4.6 Deployability and scaling
- Streamlit scales vertically and can be scaled horizontally with care, but state and concurrency patterns can get tricky.
- FastAPI is a standard backend scaling story (stateless endpoints + external session store).

---

## 5) Recommended decision framework (simple checklist)

Answer these in order:

1. **Will there be a non-Streamlit frontend within 1–2 sprints?**  
   - Yes → choose **FastAPI now** (Option B).  
   - No → Streamlit-only is fine for MVP.

2. **Is “live trace streaming” a must-have UI feature now (not later)?**  
   - Yes → **FastAPI + WS** is the clean path.  
   - No → Streamlit-only acceptable.

3. **Do you need strict separation between user and admin actions soon?**  
   - Yes → favor **FastAPI**.  
   - No → Streamlit-only acceptable (temporary).

---

## 6) Pragmatic recommendation for *this* repo (given current state)

### Suggested path: **Phase 1 = Streamlit-first MVP**, then **Phase 2 = FastAPI extraction**
Reasoning:
- Core agent logic (nodes.py, tools.py, ingestion/normalizer) is not implemented yet.
- The fastest way to validate is wiring Streamlit directly to LangGraph and DB.
- Once the agent output stabilizes (especially `final_response` JSON shape), you can lift that contract into FastAPI schemas and expose it cleanly.

This aligns with FASTAPI_DESIGN.md’s migration notes (“coexist during migration”), but flips the order: **prove agent value first, then harden into API**.

---

## 7) What changes depending on the choice

### If you choose Streamlit-only now
Minimum design commitments:
- Define a stable internal `final_response` JSON schema (even if not public).
- Decide where trace logs live (in `AgentState["logs"]` and mirrored into `st.session_state`).
- Add an “admin-only” guard for ingestion (even a simple password gate) if needed.

### If you choose FastAPI now
Minimum design commitments:
- Implement `src/llm_compass/api/` exactly as in FASTAPI_DESIGN.md:
  - schemas, routers, deps, ws trace
- Decide session store approach (in-memory dict MVP vs Redis)
- Decide auth keys storage (`.env`, config, vault, etc.)

---

## 8) Final call (one-line)
- **If the next frontend is Streamlit and MVP speed is priority:** go **Streamlit-only** (for now).  
- **If you’re building a platform/backend for multiple clients or need WS trace + auth boundaries soon:** implement **FastAPI** as the primary interface.

If you tell me your expected users (internal vs external), target UI (Streamlit vs React), and whether trace streaming is required for MVP, I can write a final “Decision + ADR-style doc” with a clear recommendation and acceptance criteria.