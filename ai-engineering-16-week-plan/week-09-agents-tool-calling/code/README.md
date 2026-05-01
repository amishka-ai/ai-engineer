# Week 9 — Code

## What lives here

- `tools/` — tool implementations (search, ask, extract).
  - `tools/search.py` — uses week-2 embedder.
  - `tools/ask.py` — wraps week-7/8 RAG.
  - `tools/extract.py` — week-5 schema extraction.
  - `tools/schemas.py` — Pydantic models + JSON schemas.
- `agent_raw.py` — hand-rolled ReAct loop.
- `agent_langgraph.py` — LangGraph version.
- `demo_session.md` — 5 multi-turn conversations with logs.
- `audit_log/` — per-session JSON of every tool call (inputs + outputs).

---

## Setup

```bash
cd code
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

`requirements.txt`:
```
anthropic
openai
pydantic
langgraph
langchain-core
chromadb
sentence-transformers
rich
python-dotenv
```

---

## How to run

```bash
# Hand-rolled
python agent_raw.py --prompt "Find me 3 Python backend candidates and summarize their team leadership experience."

# LangGraph
python agent_langgraph.py --prompt "..."
```

---

## Expected output

- Streaming (or step-by-step) trace: tool calls + observations.
- Final synthesized answer with candidate names + cited evidence.
- A JSON audit log saved to `audit_log/<timestamp>.json`.

---

## How to document results

- `demo_session.md` shows the 5 sessions verbatim.
- One paragraph: "When the agent picked the wrong tool and how I fixed it."
- Architecture diagram: tool surface + agent loop.

---

## HireLn relevance

This is **HireLn Recruiter Assistant v1**. Week 10 adds memory + MCP tool integration to make it a real assistant.
