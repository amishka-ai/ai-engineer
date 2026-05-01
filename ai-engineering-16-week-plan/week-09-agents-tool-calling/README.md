# Week 9 — Agents & Tool Calling

## Learning objective

By end of week, you can: distinguish an LLM from an agent, implement tool calling cleanly with structured schemas, build a recruiter assistant agent that uses your week-7/8 RAG as one of its tools, and reason about when an agent is the right architecture vs a single LLM call.

---

## Concepts to understand

- LLM vs agent (the actual difference)
- Tool / function calling — JSON schemas, dispatch
- ReAct (Reason + Act) pattern
- Routing vs orchestration
- Prompt chaining vs agent loops
- Failure modes: infinite loops, tool spam, wrong tool selection
- LangGraph fundamentals (nodes, edges, state)

---

## Concept → Resource → Build

| Concept | Resource | Build action |
|---------|----------|--------------|
| LLM vs agent | AI Engineering Ch. 6 (Agents) | Write 1-page comparison |
| Tool calling | Anthropic / OpenAI tool use docs | Implement 3 tools manually |
| ReAct | Hands-On Ch. 7; ReAct paper | Implement minimal ReAct loop |
| Routing | AI Engineering Ch. 6 | Add intent → handler routing |
| LangGraph | LangGraph docs (Quickstart) | Rewrite agent as LangGraph |
| Tool failure handling | AI Engineering Ch. 6 | Inject deliberate failures, test |

---

## Daily 2-hour schedule

See [`daily-plan.md`](./daily-plan.md).

---

## Weekly deliverable

A **HireLn Recruiter Assistant Agent** (v1):
- Tools:
  1. `search_candidates(query, top_k)` — uses week-2 embeddings.
  2. `ask_resume(candidate_id, question)` — uses week-7/8 RAG.
  3. `extract_jd(jd_text)` — uses week-5 schema.
- Implemented twice: once hand-rolled, once with LangGraph.
- A demo session: 5-turn recruiter conversation.

---

## HireLn application

This is HireLn's first **conversational** experience. Recruiter says: "Find me 3 backend candidates with FastAPI, summarize their leadership experience." The agent decomposes the request, calls the right tools, synthesizes the answer.

---

## Definition of done

- [ ] 3 tools implemented with JSON schemas.
- [ ] Hand-rolled agent loop runs without infinite loops.
- [ ] LangGraph version works on the same tools.
- [ ] Demo conversation logged.
- [ ] You can describe in 3 paragraphs when to use an agent vs a single call.
- [ ] LinkedIn draft.

---

## Common mistakes to avoid

- ❌ Vague tool descriptions — the LLM picks tools based on these.
- ❌ Tool schemas that don't validate; loose params confuse the model.
- ❌ Letting agents run forever without a step limit.
- ❌ Mixing "thinking" tokens with the final user-facing answer.
- ❌ Treating every problem as agent-shaped. Most aren't.

---

## Portfolio artifact this week

- **GitHub-ready artifact:** `agent_raw.py` (no framework) + `agent_langgraph.py` (LangGraph) calling the same 3 HireLn tools (search, ask, extract) + `demo_session.md` with 5 multi-turn conversations + per-decision audit log JSON files.
- **LinkedIn post hook:** *"Built a recruiter agent that calls 3 tools — and ran it twice (raw vs LangGraph). Here's the trace, and what I'd pick next time."*
- **Demo evidence to capture:** full audit log of one decomposed request ("find 3 backend candidates with FastAPI, summarize their leadership") + tool-surface architecture diagram.
- **Builds on:** Weeks 2 (matching), 5 (extraction schema), 7/8 (RAG) — the agent's tools.
- **Feeds into:** Week 10 (memory + MCP make it a real assistant), Week 15 (capstone uses this agent as orchestrator).

---

## Reflection questions

1. What's the actual difference between an LLM and an agent?
2. When is ReAct the right pattern vs simple tool calling?
3. How do you prevent infinite loops in an agent?
4. Why are tool descriptions sometimes more important than the prompt?
5. When would you choose LangGraph vs a hand-rolled loop?
6. How do you evaluate an agent? (Preview week 11.)
7. What HireLn use cases should NOT be agentic?
