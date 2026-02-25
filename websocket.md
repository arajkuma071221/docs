WebSockets aren’t required to make LLM Compass work, but they solve a *specific* requirement: **real-time, server→client streaming of traceability while the agent is still running** (see FASTAPI_DESIGN.md §6 “Real-Time Traceability” and CODEBASE_GUIDE.md sections about `AgentState["logs"]` / traceability).

## What problem WebSockets solve here
### 1) Live “Agent Thought Process” streaming
The LangGraph run can take multiple steps (validator → refiner → discovery → ranking → synthesis). Users benefit from seeing progress like:
- “Analyzing intent…”
- “Searching benchmarks…”
- “Ranking 12 models…”
- “Generating response…”

With a normal REST call:
- the client sends `POST /query`
- it **waits** until everything finishes
- only then it receives the response (including logs)

With a WebSocket:
- the UI can connect to `WS /ws/trace/{session_id}`
- the server can **push TraceEvent messages immediately** as each node runs
- the UI renders a live trace panel while the HTTP request is still processing

This is the main reason mentioned in the design doc.

### 2) Better UX for long-running jobs (avoid “it’s frozen”)
Ranking + DB queries + embedding/vector search + LLM calls can take seconds to minutes depending on data size and provider latency.

WebSockets let you provide:
- progress messages
- partial intermediate results (optional)
- graceful “done/error” events

### 3) Decoupling execution from the response payload
If the trace becomes large, putting it all into the final HTTP response is inefficient. Streaming lets you:
- keep final response clean (the *answer*)
- stream verbose trace separately

## When you *don’t* need WebSockets
You can skip them if:
- Streamlit is the only UI and you’re okay with “spinner + final output”
- you don’t need truly live trace (you can show logs after completion)
- you’re not supporting multiple frontends that need a standard streaming protocol

For Streamlit specifically: you can simulate “streaming” by updating UI during execution (placeholders), but it’s not the same as a backend push channel shared across clients.

## Alternatives (if you want “streaming” without WebSockets)
- **Server-Sent Events (SSE)**: simpler one-way streaming over HTTP; good if you only need server→client events.
- **Polling**: `POST /query` returns `job_id`, UI calls `GET /jobs/{id}` repeatedly. Simple but slower UX and more load.
- **Chunked HTTP streaming**: possible, but more awkward with proxies/load balancers and tooling.

## Decision summary
- **WebSockets are needed only if “live traceability/progress streaming” is a core feature** (as FASTAPI_DESIGN.md assumes).
- If you’re MVP-ing with Streamlit and don’t need live trace, **skip WebSockets** until you actually have multi-step agent execution and want the trace panel to update in real time.