# Week 9 Build Task — HireLn Recruiter Assistant Agent (v1)

## Problem statement

Build a recruiter assistant that takes natural-language requests, decides which HireLn capability to invoke (search, ask, extract), executes those tools, and returns a synthesized answer with citations. Build it twice: once raw, once in LangGraph.

---

## Inputs

- A free-form recruiter prompt, e.g., "Find me 3 backend candidates with FastAPI experience and tell me who has led teams."

---

## Outputs

- An agent that:
  - Decomposes the request.
  - Calls `search_candidates`, then `ask_resume` for each.
  - Synthesizes a structured answer with citations.
- Two implementations: `agent_raw.py` (no framework) and `agent_langgraph.py`.
- A `demo_session.md` with 5 multi-turn conversations.

---

## Tech stack suggestion

- `anthropic` SDK (preferred — strong tool use) or `openai`.
- `pydantic` for tool schemas.
- `langgraph` (the LangGraph subset of LangChain) — install minimally.
- Reuse week-2 embeddings, week-7/8 RAG.

---

## Step-by-step implementation plan

### Day 1 — LLM vs agent + read
- Read AI Engineering Ch. 6 (Agents).
- Read Hands-On Ch. 7.
- Sketch the assistant's tool surface.

### Day 2 — Define 3 tools
- `search_candidates(query, top_k)` — calls your week-2 embedder.
- `ask_resume(candidate_id, question)` — calls your week-7/8 RAG.
- `extract_jd(jd_text)` — returns structured fields per week-5 schema.
- Pydantic schemas + JSON schema export.

### Day 3 — Hand-rolled ReAct loop
- `agent_raw.py`:
  - Loop: call LLM with tools → if tool call, dispatch → append result → recall.
  - Hard step limit (e.g., 6).
  - Log every step.

### Day 4 — Failure cases
- Inject deliberate errors (tool returns garbage, wrong types).
- Verify the agent recovers or fails gracefully.

### Day 5 — LangGraph version
- `agent_langgraph.py`:
  - Define state, nodes (router, tool_caller, finalizer).
  - Edges based on tool-call vs end.

### Day 6 — Demo + polish
- 5 multi-turn conversations, save in `demo_session.md`.
- Side-by-side: raw vs LangGraph for the same input.

### Day 7 — Reflect & ship
- Tag `week-09-done`. Update tracker. LinkedIn post.

---

## Acceptance criteria

- [ ] 3 tools with validated schemas.
- [ ] Both raw and LangGraph agents work on the same prompts.
- [ ] Step limit enforced.
- [ ] 5 demo sessions logged.
- [ ] Audit log: every tool call recorded with inputs/outputs.

---

## Stretch goals

- Add a `reject_offensive_query` guardrail.
- Stream the agent's reasoning to the CLI as it works.
- Add a 4th tool: `compare_candidates(ids, criteria)`.
- Build a tiny chat UI (Streamlit/Chainlit).

---

## How to make it portfolio-ready

- Loom video of a multi-turn session.
- Architecture diagram showing tools.
- Discussion of when *not* to use an agent.
- HireLn relevance: this is **the recruiter assistant MVP**.
