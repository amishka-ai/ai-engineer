# AI Engineering — 16-Week Self-Study Plan

A structured, build-first learning path for becoming a production-grade AI engineer in 16 weeks, while simultaneously building portfolio artifacts that feed directly into **HireLn** (an AI interview platform).

---

## Why this plan exists

Most AI learning is either too academic (math-heavy, no shipping) or too shallow (use the OpenAI API, call yourself an AI engineer). This plan sits in the middle:

- **Concept → Resource → Build** for every week.
- Every week produces a **portfolio artifact** that is also a **HireLn building block**.
- 2 hours/day, 7 days/week, 16 weeks = **224 hours** of focused, shipped work.
- No theory without code. No code without a reflection note.

By week 16, you will have:
- A self-implemented mini-GPT.
- A working RAG system over resumes/JDs.
- A recruiter agent with tools and memory.
- An LLM-as-judge eval pipeline.
- A capstone end-to-end AI interview intelligence system.
- A GitHub portfolio + LinkedIn narrative.

---

## Who this plan is for

- Senior software / product engineers transitioning into AI engineering.
- Builders who already know how to ship code but want to ship **AI systems** with real evals, retrieval, agents, and reasoning.
- People who learn best by building things that matter — in this case, a real product (HireLn).

Assumptions:
- Comfortable with Python, Git, Docker, REST APIs.
- Comfortable reading papers slowly (not necessarily writing them).
- 2 hours/day available, ideally same time slot.

---

## Daily 2-hour structure

| Block | Time | Purpose |
|-------|------|---------|
| Concept understanding | 20 min | Watch a video / re-read a section / sketch the idea on paper |
| Reading | 35 min | Book chapter / blog / paper section |
| Build / code | 55 min | Implement, run, debug |
| Notes + reflection | 10 min | Update `notes.md`, list confusions, log progress |

See [`study-rhythm.md`](./study-rhythm.md) for the full daily and weekly cadence.

---

## Weekly rhythm (every week)

| Day | Focus |
|-----|-------|
| 1 | Understand the concept |
| 2 | Read the book/resource |
| 3 | First implementation |
| 4 | Improve implementation |
| 5 | Apply to HireLn |
| 6 | Debug + document |
| 7 | Review + portfolio note |

Each weekly folder contains everything you need: `README.md`, `notes.md`, `build-task.md`, `daily-plan.md`, `resources.md`, and a `code/` directory.

---

## How this connects to HireLn

HireLn = AI interview platform. Every weekly artifact maps to a real HireLn capability:

| Week | HireLn capability |
|------|-------------------|
| 1 — Neural nets | Foundation: know what training means |
| 2 — Tokenization/embeddings | Resume + JD parsing & matching |
| 3 — Transformer internals | Understand model behavior |
| 4 — Mini-GPT | Interview question generation foundations |
| 5 — Lifecycle/eval | Output reliability for recruiters |
| 6 — Fine-tuning/LoRA | Custom extraction + interview-style tuning |
| 7 — RAG | Resume/JD Q&A |
| 8 — Production RAG | Safer recruiter-facing Q&A |
| 9 — Agents | Recruiter assistant |
| 10 — MCP/memory | Recruiter assistant with tool access + memory |
| 11 — Evals/LLM judge | Candidate answer scoring |
| 12 — Reasoning | Hiring recommendation engine |
| 13 — Multimodal | Video interview / portfolio analysis |
| 14 — Diffusion | Generative AI breadth |
| 15 — Capstone | Full HireLn AI prototype |
| 16 — Production | Shipped, monitored, portfolio-ready |

Full mapping: [`hireln-application-map.md`](./hireln-application-map.md).

---

## How to use this repo

1. **Day 0 — do the setup once.** Open [`setup.md`](./setup.md) and complete the ~90-minute checklist (accounts, env, sample-data folder, git). Do not skip this.

2. **Read the root files in this order:**
   - [`README.md`](./README.md) (you are here)
   - [`setup.md`](./setup.md) — Day-0 prerequisites
   - [`study-rhythm.md`](./study-rhythm.md) — daily/weekly cadence
   - [`books-and-resources.md`](./books-and-resources.md) — what to read when
   - [`portfolio-tracker.md`](./portfolio-tracker.md) — track your shipped artifacts
   - [`hireln-application-map.md`](./hireln-application-map.md) — week → product feature
   - [`weekly-progress-template.md`](./weekly-progress-template.md) — copy this each week

3. **Each week, open the week folder.** Read `README.md` first (especially the **Portfolio artifact this week** section), then follow `daily-plan.md`. Write notes into `notes.md`. Build into `code/`.

4. **End of each week:** update `portfolio-tracker.md`, write the LinkedIn paragraph, tag the commit `week-NN-done`.

5. **End of 16 weeks:** push capstone, write portfolio README, post the journey, start applying / leveling up HireLn.

---

## Final portfolio goal

By week 16, your GitHub should have:

- ✅ 16 weekly subprojects, each with a working artifact and a write-up.
- ✅ One capstone repo: **HireLn AI Interview Intelligence System** (RAG + agents + evals + reasoning).
- ✅ One architecture diagram of the capstone.
- ✅ A LinkedIn post per week (16 posts) telling the journey.
- ✅ A final "AI engineer transition" post linking to all artifacts.

That portfolio is the credential. The plan exists to produce it.

---

## Books and resources at a glance

1. *Build a Large Language Model From Scratch* — Sebastian Raschka
2. *Hands-On Large Language Models* — Jay Alammar & Maarten Grootendorst
3. *AI Engineering* — Chip Huyen
4. *Designing Machine Learning Systems* — Chip Huyen
5. Hugging Face LLM Course
6. Official MCP documentation
7. LangGraph / LangChain documentation
8. *Generative Deep Learning* — David Foster
9. Jay Alammar's visual transformer/attention blog posts

See [`books-and-resources.md`](./books-and-resources.md) for week-by-week mapping.

---

## License

Personal study repo. Code samples MIT unless noted.
