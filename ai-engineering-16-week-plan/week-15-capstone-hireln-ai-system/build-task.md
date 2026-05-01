# Week 15 Build Task — HireLn AI Interview Intelligence System (Capstone)

## Problem statement

Integrate weeks 1–14 into a single working system. End user is a recruiter; the system supports six flows end-to-end and gates AI outputs with an eval judge.

---

## Inputs

- 5 resumes + 5 JDs (`data/hireln-samples/`).
- 1 set of interview Q&A per candidate (synthetic).
- Eval rubric from week 11.

---

## Outputs

- Capstone repo with:
  - `parse/` (week 5/6 schemas).
  - `match/` (week 2 + 7/8 retrieval).
  - `qa/` (week 7/8 RAG).
  - `agent/` (week 9/10 with memory + MCP).
  - `recommend/` (week 12 reasoning).
  - `judge/` (week 11 LLM-as-judge).
  - `app.py` (CLI or Streamlit).
  - `architecture.md`.
  - `demo.md`.

---

## Tech stack suggestion

- Reuse everything you've already built. Don't introduce new dependencies.
- Optionally Streamlit for UI (`streamlit run app.py`).
- A single `pyproject.toml` or `requirements.txt`.

---

## Step-by-step implementation plan

### Day 1 — Architecture
- Whiteboard the system. Save as `architecture.md`.
- List interfaces between components.
- Decide on contracts (function signatures + schemas).

### Day 2 — Plumbing
- Create `hireln-capstone/` (or top-level `code/`).
- Symlink/copy components from prior weeks.
- Write thin adapter modules so each component is callable from the same place.

### Day 3 — Flow 1–3 working
- Upload + parse resume.
- Upload + parse JD.
- Match candidates.
- Verify against fixtures.

### Day 4 — Flow 4–5 working
- `ask_resume` flow with citations.
- `recommend` flow with reasoning model + structured output.

### Day 5 — Eval gate + audit log
- Wire `judge.score(recommendation)` between `recommend` and display.
- If score ≥ threshold → show. Else → "needs human review".
- Save every decision to `audit_log/`.

### Day 6 — Demo + polish
- 3 end-to-end demo scenarios:
  - Clear hire.
  - Clear no-hire.
  - Ambiguous → judge flags.
- Save outputs in `demo.md` (with screenshots if Streamlit).

### Day 7 — Reflect & ship
- Tag `week-15-done`. Update tracker. LinkedIn post.

---

## Acceptance criteria

- [ ] All 6 flows wired and runnable.
- [ ] One command to run a demo end-to-end.
- [ ] `architecture.md` present and accurate.
- [ ] `demo.md` shows 3 scenarios.
- [ ] Audit log written for each decision.
- [ ] Eval gate triggers on ambiguous case.

---

## Stretch goals

- Streamlit UI with all 6 flows accessible.
- Persistent recruiter memory (week 10 carryover).
- Add the multimodal demo (week 13) as a side panel.
- Wire MCP server (week 10) to a real-feeling integration.

---

## How to make it portfolio-ready

- Polished `architecture.md` with diagram.
- 60-second Loom of full flow.
- 3 demo scenarios in README.
- A "What I'd build next" section.
- HireLn relevance: this is the centerpiece of your portfolio.
