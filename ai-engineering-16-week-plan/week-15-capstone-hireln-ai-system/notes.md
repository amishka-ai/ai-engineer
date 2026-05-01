# Week 15 Notes — Capstone

## Concept summary

> 5 sentences: what the capstone is, what it isn't, and why it's the cap of the journey.

...

---

## My explanation in simple words

### System architecture (text version)
- Frontend: CLI or Streamlit.
- Orchestrator: recruiter agent (week 9/10) with memory.
- Tools: parse_resume, parse_jd, match_candidates, ask_resume, recommend.
- Eval gate: judge between recommend and display.
- Storage: Chroma (vectors) + SQLite (memory + audit).
- LLM mix:
  - Cheap fast model (Haiku-class) → parsing, matching.
  - RAG model (Sonnet-class) → ask_resume.
  - Reasoning model (Opus + extended thinking, or o-series) → recommend.

### Flow walkthrough
1. Recruiter uploads JD + (eventually) candidate batch.
2. Each resume → `parse_resume` → stored.
3. Each resume + JD → embeddings → indexed.
4. Recruiter asks: "Find top 3 for this JD."
5. Agent → `match_candidates(jd, top=3)` → returns ranked list.
6. Recruiter: "Tell me about Alice's leadership."
7. Agent → `ask_resume(alice, "leadership")` → grounded answer.
8. Recruiter: "Should we hire Alice?"
9. Agent → `recommend(alice, jd, qa)` → reasoning model.
10. Eval judge scores; if ≥ threshold, display; else surface concerns.

---

## Diagrams to draw

- [ ] Architecture diagram (Excalidraw or hand).
- [ ] Sequence diagram of one full recommendation flow.
- [ ] Audit log schema.

---

## Key terms

| Term | One-line definition |
|------|---------------------|
| Eval gate | A judge score must clear a threshold before output is shown |
| Audit log | Per-decision record: inputs, outputs, scores |
| Cost ceiling | Max $/recommendation enforced upstream |
| Failure UX | What the system says when it can't answer |

---

## Confusing points

- [ ] What goes in audit log vs memory?
- [ ] How to prevent the judge from blocking too aggressively?
- [ ] Where does reasoning trace live (logged or shown)?

---

## How this applies to HireLn

This **is** HireLn AI v0. Everything from week 16 onward (production hardening, monitoring, cost) builds on this base.

---

## Interview-style questions

1. Walk me through your capstone architecture.
2. Why is there an eval gate?
3. Why did you mix model tiers?
4. How would you scale this from 5 resumes to 50,000?
5. What's the riskiest failure mode?
6. What's the next feature?

---

## End-of-week reflection

**What clicked:** ...
**Still fuzzy:** ...
**Score 1–5:** ___
