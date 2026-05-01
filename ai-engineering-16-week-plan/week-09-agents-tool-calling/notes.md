# Week 9 Notes — Agents & Tool Calling

## Concept summary

> 5 sentences: what an agent is and why we couldn't just use a longer prompt.

...

---

## My explanation in simple words

### LLM vs agent
- LLM: input → output, single call.
- Agent: input → loop(decide tool → call → observe → continue) → output.

### Tool calling mechanics
1. Define tool with name + description + JSON schema for params.
2. Pass tools in the API call.
3. Model returns either a final answer or a tool call.
4. You execute the tool, append result, call again.
5. Loop until model returns final answer (or step limit hit).

### ReAct
- Thought → Action → Observation → Thought → ...
- Forces explicit reasoning before each tool call.

### Failure modes & fixes
| Failure | Fix |
|---------|-----|
| Infinite loop | Hard step limit |
| Wrong tool | Tighter descriptions, fewer tools |
| Bad params | Pydantic-validated schemas |
| Tool returns junk | Tool error → model gets to retry once |
| Hallucinated tool | Reject any name not in tools list |

---

## Diagrams to draw

- [ ] Single LLM call vs agent loop.
- [ ] ReAct trace example.
- [ ] LangGraph state diagram for HireLn agent.

---

## Key terms

| Term | One-line definition |
|------|---------------------|
| Tool | Callable function exposed to the LLM |
| Tool schema | JSON schema describing inputs |
| Tool call | LLM's structured request to invoke a tool |
| ReAct | Reason+Act prompting pattern |
| Routing | Choose between handlers based on intent |
| Orchestration | Coordinate multiple steps/tools |
| LangGraph | Graph-based agent framework over LangChain |
| Step limit | Cap on agent loop iterations |

---

## Confusing points

- [ ] When should the agent decompose vs when should I decompose for it?
- [ ] How small can tools be before they confuse the model?
- [ ] Where does memory go? (Preview week 10.)

---

## How this applies to HireLn

- Recruiter assistant: natural-language interface to all HireLn capabilities.
- Tool surface defines what the agent can do — this is product design, not just engineering.
- Audit trail (each tool call logged) is critical for hiring compliance.

---

## Interview-style questions

1. Walk me through one ReAct iteration.
2. How do you design a tool schema for reliability?
3. Why is "fewer, sharper tools" usually better?
4. What's the eval metric for agent task success?
5. When do you pick LangGraph vs raw API calls?
6. How do you debug a failing agent?
7. What's an anti-pattern for agents?

---

## End-of-week reflection

**What clicked:** ...
**Still fuzzy:** ...
**Score 1–5:** ___
