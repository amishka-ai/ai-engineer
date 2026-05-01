# Week 10 Notes — Context Engineering, MCP, Memory

## Concept summary

> 5 sentences explaining what changes when you go from "agent with tools" to "agent with context + memory + MCP".

...

---

## My explanation in simple words

### Context engineering — the layers
1. System prompt (identity + behavior).
2. Retrieved context (RAG output).
3. Memory (long-term notes, short-term history summary).
4. Current user message.
5. Tools available + descriptions.
6. Output schema / examples.

Order, length budget, and refresh policies all matter.

### Short-term vs long-term memory
- Short-term: this conversation, last N turns.
- Long-term: persistent across sessions (recruiter prefs, candidate decisions).
- Episodic (what happened) vs semantic (what we know).

### MCP in one minute
- Protocol that standardizes how AI clients talk to tools / data sources.
- A server exposes resources, tools, prompts.
- A client connects, lists capabilities, calls tools.
- Transport: stdio or HTTP.

### Why MCP instead of just APIs?
- Standardization → reusable across hosts (Claude Desktop, Cursor, your own agent).
- Capability discovery → no hand-coded tool list per client.

---

## Diagrams to draw

- [ ] Context window layout: ordered sections.
- [ ] Memory architecture: short-term + long-term + retrieval.
- [ ] MCP topology: client ↔ server ↔ data source.
- [ ] Conversation summarization flow.

---

## Key terms

| Term | One-line definition |
|------|---------------------|
| Context engineering | Deliberate design of what goes into the model's context |
| Context window | Max tokens the model can consume per request |
| Eviction | Removing old context when budget is exceeded |
| Summarization | Compressing old turns into a brief recap |
| Long-term memory | Persistent store of facts across sessions |
| Scratchpad | Temporary thinking space |
| MCP | Model Context Protocol — open standard for AI tool/data integration |
| MCP server | Process that exposes capabilities to clients |
| MCP client | Process that consumes server capabilities |
| A2A | Agent-to-agent communication |

---

## Confusing points

- [ ] When to summarize vs evict?
- [ ] How to keep long-term memory from drifting / contradicting itself?
- [ ] MCP transport choice: stdio vs HTTP — when?

---

## How this applies to HireLn

- Recruiter has continuity: "Show me the 3 backend candidates from yesterday."
- Privacy: long-term memory must respect candidate consent + GDPR.
- MCP integrations make the assistant pluggable — connect to ATS, calendar, Slack without rewriting the agent.

---

## Interview-style questions

1. Walk me through the layers of a well-engineered prompt.
2. How would you implement summarization-based memory?
3. What does an MCP server actually expose?
4. When does MCP justify its complexity vs raw API integration?
5. How do you keep long-term memory consistent?
6. When would multi-agent beat single-agent?

---

## End-of-week reflection

**What clicked:** ...
**Still fuzzy:** ...
**Score 1–5:** ___
