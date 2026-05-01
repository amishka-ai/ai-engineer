# Week 10 — Code

## What lives here

- `agent_v2/` — refactored agent with explicit context layers.
  - `context.py` — composes system / instructions / memory / tools / examples.
  - `memory_short.py` — rolling summary.
  - `memory_long.py` — persistent store.
- `mcp_servers/recruiter_notes/` — custom MCP server.
  - `server.py` — implements `add_note` + `get_notes`.
- `mcp_client.py` — agent-side MCP client.
- `demo_multi_session.md` — Day 1 + Day 2 transcripts.
- `memory_store.sqlite` — long-term memory file.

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
mcp
langgraph
langchain-core
pydantic
tiktoken
rich
python-dotenv
```

---

## How to run

```bash
# 1. Run MCP server (terminal A)
python -m mcp_servers.recruiter_notes.server

# 2. Run agent v2 with MCP integration (terminal B)
python -m agent_v2.run --user recruiter1

# Day 1 example session
> "Remember that Bob is a no-go due to availability."
> "Find me 3 backend candidates."

# (close, reopen)
# Day 2 example session
> "Among the candidates we discussed yesterday, who is closest to a Senior Backend Engineer role?"
> (Agent should recall the Bob no-go AND yesterday's candidates.)
```

---

## Expected output

| Component | Expected |
|-----------|----------|
| Agent | Composes context with explicit sections; logs which sections fired. |
| Short-term memory | Triggers summarization at threshold (e.g., > 8 turns). |
| Long-term memory | Recalls "Bob is a no-go" in Day 2. |
| MCP server | Lists tools when client connects; tools execute and return results. |

---

## How to document results

- Embed Day 1 + Day 2 transcripts in `demo_multi_session.md`.
- Diagram the context layout.
- Note what gets stored long-term vs not (privacy).

---

## HireLn relevance

This is **HireLn Recruiter Assistant v2** — continuity + integrations. From here, the system is wired for production grade work.
