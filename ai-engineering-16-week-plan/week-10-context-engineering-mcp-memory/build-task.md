# Week 10 Build Task — Recruiter Assistant v2 (Context + Memory + MCP)

## Problem statement

Upgrade your week-9 agent with deliberate context engineering, short-term + long-term memory, and one MCP integration. The agent must remember things across sessions and call at least one MCP-exposed tool.

---

## Inputs

- Conversations from week-9 demo as a starting fixture.
- A custom MCP server you write (notes / calendar / availability stub).

---

## Outputs

- Refactored agent with explicit context layout.
- Memory layer:
  - Short-term: rolling summary of conversation beyond N turns.
  - Long-term: SQLite or JSON file persisting across sessions.
- A working MCP server (Python).
- Multi-session demo: Day 1 conversation → Day 2 conversation refers back to Day 1.

---

## Tech stack suggestion

- Continue from week 9 (Anthropic + LangGraph).
- `mcp` Python package (official SDK).
- `sqlite3` or simple JSON file for long-term memory.
- `tiktoken` for context budget tracking.

---

## Step-by-step implementation plan

### Day 1 — Audit context
- Audit your week-9 prompt. Identify implicit sections.
- Refactor into explicit layers (system / instructions / memory placeholders / tools / examples / user).

### Day 2 — Short-term memory
- Add rolling summary: when convo > N turns, summarize the oldest into a 100-word recap.
- Keep last K verbatim turns + summary block.

### Day 3 — Long-term memory
- Add `remember(fact)` tool the agent can invoke.
- Store in JSON or SQLite keyed by user_id / candidate_id.
- On new sessions, retrieve relevant memories via embedding or simple filter.

### Day 4 — MCP — read & set up
- Read all top-level MCP docs.
- Install MCP Python SDK.
- Run a sample server.

### Day 5 — Build a custom MCP server
- Pick: `recruiter-notes` server with tools `add_note(candidate, text)` and `get_notes(candidate)`.
- Or: `calendar-stub` with `list_slots(week)`, `book_slot(slot)`.

### Day 6 — Connect agent to MCP
- Agent's tool list includes both native tools (week 9) and MCP-discovered tools.
- Run a 2-day demo: yesterday's note retrieved today.

### Day 7 — Reflect & ship
- Tag `week-10-done`. Update tracker. LinkedIn post.

---

## Acceptance criteria

- [ ] Context layout documented.
- [ ] Summarization triggers at threshold.
- [ ] Long-term memory persists across `python` runs.
- [ ] MCP server runs and exposes ≥ 2 tools.
- [ ] Agent successfully calls an MCP tool.
- [ ] Multi-session demo logged.

---

## Stretch goals

- Use MCP's resources concept (not just tools).
- Add memory privacy controls (`forget_candidate(id)`).
- Build a 2-agent system: recruiter agent + candidate-screening agent.
- Connect to a real MCP server (e.g., a public-fixture filesystem or Postgres MCP server).

---

## How to make it portfolio-ready

- Diagram of context layout + memory architecture.
- Loom of a multi-session demo (Day 1 vs Day 2).
- Discussion of GDPR-relevant memory choices.
- HireLn relevance: this is what makes the assistant feel like an assistant, not a chatbot.
