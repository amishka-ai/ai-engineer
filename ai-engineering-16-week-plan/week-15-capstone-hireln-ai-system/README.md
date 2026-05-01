# Week 15 — Capstone: HireLn AI Interview Intelligence System

## Learning objective

Integrate everything from weeks 1–14 into a single end-to-end **HireLn AI MVP**: upload resume → create JD → match candidates → ask questions about a candidate → generate interview recommendation → all gated by evals.

This is the artifact that becomes the centerpiece of your portfolio.

---

## What you're building

A working capstone with 6 user-facing flows:

1. **Upload resume** → parsed into structured fields (week 5/6 schema).
2. **Create JD** → parsed into structured fields.
3. **Match candidates** → top-K resumes per JD (week 2 + 7/8 retrieval).
4. **Ask questions over a candidate profile** → grounded RAG answer with citations (week 7/8).
5. **Generate interview recommendation** → reasoning model output with strengths / risks / evidence (week 12).
6. **Eval gate** → LLM-as-judge (week 11) scores the recommendation before display.

Underneath: the recruiter agent (week 9/10) orchestrates flows 3–6.

---

## Concepts in scope

This week is **integration**, not new theory. You'll re-use:
- Week 2 embeddings.
- Week 5 schemas + eval dataset.
- Week 6 fine-tune (optional plug-in).
- Week 7/8 RAG.
- Week 9/10 agent + memory + MCP.
- Week 11 LLM-as-judge.
- Week 12 reasoning model.

---

## Concept → Resource → Build

| Concept | Resource | Build action |
|---------|----------|--------------|
| System integration | AI Engineering Ch. 8 | Glue all components |
| Architecture diagram | Whiteboard / Excalidraw | Diagram before coding |
| End-to-end testing | Your eval datasets | Run full pipeline on 5 cases |
| Demo design | Your own product sense | Build a CLI or Streamlit UI |

---

## Daily 2-hour schedule

See [`daily-plan.md`](./daily-plan.md).

---

## Weekly deliverable

- `hireln-capstone/` — single repo (or sub-repo) with all components wired together.
- `architecture.md` — system architecture diagram + descriptions.
- `demo.md` — 3 end-to-end scenarios with screenshots / output.
- (Optional) Streamlit or Chainlit UI.

---

## HireLn application

This **is** HireLn AI v0. The actual product. From here, week 16 hardens it for production.

---

## Definition of done

- [ ] All 6 flows working.
- [ ] Eval gate active: recommendation only displayed if judge score ≥ threshold.
- [ ] Architecture diagram in `architecture.md`.
- [ ] 3 end-to-end demo scenarios documented.
- [ ] Audit log: every AI decision logged with inputs/outputs/scores.
- [ ] LinkedIn draft.

---

## Common mistakes to avoid

- ❌ Trying to perfect a component this week. Re-use what you have; iterate later.
- ❌ Big-bang integration on Day 7. Integrate incrementally Days 2–6.
- ❌ Skipping the architecture diagram — you need it for portfolio + week 16.
- ❌ No demo script — without one you can't reproduce or show this.
- ❌ Adding new features instead of integrating existing ones.

---

## Portfolio artifact this week

- **GitHub-ready artifact:** `hireln-capstone/` repo with all 6 flows wired together + `architecture.md` (with embedded diagram) + `demo.md` containing 3 end-to-end scenarios (clear hire / clear no-hire / ambiguous-judge-flagged) + an audit log directory.
- **LinkedIn post hook:** *"16 weeks of AI engineering — here's the capstone that ties it all together: resume parsing, RAG, agents, evals, and a reasoning-model recommendation gate."*
- **Demo evidence to capture:** 60-second Loom of one full flow end-to-end + the architecture diagram + the 3 demo scenario outputs.
- **Builds on:** Everything from weeks 1–14.
- **Feeds into:** Week 16 (productionize).

---

## Reflection questions

1. Which component was the weakest link? Why?
2. Where did integration cost more time than expected?
3. What would you redesign with hindsight?
4. Which flow surprises you (positively or negatively)?
5. What's the next 1 feature you'd add post-week-16?
6. What's the riskiest thing in this system from a recruiter's perspective?
