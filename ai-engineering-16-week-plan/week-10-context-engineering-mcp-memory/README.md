# Week 10 — Context Engineering, MCP & Memory

## Learning objective

By end of week, you can: design what goes into the LLM's context window deliberately, give your agent short-term + long-term memory, and integrate a real tool via the Model Context Protocol (MCP).

---

## Concepts to understand

- Context engineering (system prompt, retrieved context, history, instructions, output schema)
- Context optimization (compression, summarization, eviction)
- Short-term memory (conversation history, scratchpad)
- Long-term memory (persistent store + retrieval)
- Episodic vs semantic memory
- MCP — Model Context Protocol (servers, clients, capabilities, transports)
- A2A (Agent-to-Agent) and multi-agent systems (preview)

---

## Concept → Resource → Build

| Concept | Resource | Build action |
|---------|----------|--------------|
| Context engineering | AI Engineering Ch. 6; Anthropic context guide | Audit your week-9 agent prompt; redesign |
| Memory layers | LangGraph memory docs | Add short-term + long-term memory |
| MCP fundamentals | Official MCP docs | Read all top-level pages |
| Build MCP server | MCP Python SDK | Build a simple MCP server (e.g., notes/calendar) |
| Connect agent to MCP | MCP client docs | Wire your week-9 agent to consume the server |
| A2A / multi-agent | AI Engineering Ch. 6 | Sketch a 2-agent design for HireLn |

---

## Daily 2-hour schedule

See [`daily-plan.md`](./daily-plan.md).

---

## Weekly deliverable

A **HireLn Recruiter Assistant v2** with:
- Deliberate context construction (system / instructions / memory / tools / examples).
- Short-term memory: conversation history with summarization beyond N turns.
- Long-term memory: persistent recruiter notes (e.g., "Alice rejected at offer stage").
- One MCP tool integration: a small custom MCP server (e.g., a "recruiter notes" or "calendar" stub) consumed by the agent.

---

## HireLn application

Recruiter assistant remembers:
- Who you've talked about ("3 candidates we discussed yesterday").
- What you've decided ("don't shortlist Bob — bad culture fit").
- Where data lives via MCP (calendar / ATS / notes).

---

## Definition of done

- [ ] Context construction is explicit and documented.
- [ ] Short-term memory uses summarization beyond a threshold.
- [ ] Long-term memory persists across sessions.
- [ ] One working MCP server (custom) + agent consuming it.
- [ ] Demo session shows memory + MCP being used.
- [ ] LinkedIn draft.

---

## Common mistakes to avoid

- ❌ Stuffing everything into the system prompt — it's not infinite, and not all parts deserve equal priority.
- ❌ Using long-term memory for things that should be parameters (current task state).
- ❌ Building "all memory all the time" — most queries don't need history.
- ❌ Treating MCP as just "another framework" — it's a protocol, not a library.
- ❌ Forgetting to add eviction/summarization policies.

---

## Portfolio artifact this week

- **GitHub-ready artifact:** Recruiter agent v2 with explicit context layout + short-term summarization + persistent long-term memory (SQLite) + a custom MCP server (`recruiter-notes`) the agent consumes + `demo_multi_session.md` with Day 1 + Day 2 transcripts.
- **LinkedIn post hook:** *"MCP in 1 hour — connecting my recruiter agent to a notes server. Why a protocol beats one-off integrations."*
- **Demo evidence to capture:** Day 2 transcript that recalls Day 1 facts + screenshot of MCP server's tool listing + diagram of context layout.
- **Builds on:** Week 9 agent.
- **Feeds into:** Week 15 (capstone uses the same memory + MCP layer).

---

## Reflection questions

1. What sections deserve top vs bottom of context? Why?
2. What's the difference between short-term and long-term memory in practice?
3. When does summarizing history hurt more than help?
4. Why MCP over just bespoke tool wrappers?
5. What does an MCP server actually expose?
6. How would you design memory privacy for HireLn (GDPR-like)?
7. When does a multi-agent system beat a single agent?
