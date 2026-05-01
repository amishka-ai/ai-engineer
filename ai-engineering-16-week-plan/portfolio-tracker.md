# Portfolio Tracker

Update this every Sunday. Status options: `Not started` / `In progress` / `Shipped` / `Polished`.

---

## Master tracker

| Week | Concept | Build artifact | Status | GitHub-ready? | LinkedIn post idea | HireLn relevance |
|------|---------|----------------|--------|---------------|--------------------|------------------|
| 01 | Neural networks basics | MNIST classifier from scratch (numpy + a torch version) | Not started | No | "I built a neural net from scratch — here's what backprop *actually* does" | Foundation for trusting model outputs in HireLn |
| 02 | Tokenization, embeddings, attention | Resume↔JD similarity tool using embeddings | Not started | No | "How a hiring platform decides if a resume matches a JD — embeddings explained" | Candidate matching MVP |
| 03 | Transformer internals | Hand-built scaled dot-product + multi-head attention | Not started | No | "I implemented attention from scratch — here's the one diagram that finally made it click" | Knowing why LLMs misread JDs |
| 04 | Causal transformer / mini-GPT | Tiny GPT trained on a small corpus | Not started | No | "I trained a tiny GPT on my own data — here's what I learned about generation" | Generation foundation for interview Qs |
| 05 | LLM lifecycle + eval | Eval dataset for resume/JD parsing | Not started | No | "Why most AI features ship without evals — and what I built instead" | Output reliability |
| 06 | Optimization + LoRA | LoRA fine-tune simulation on instruction dataset | Not started | No | "LoRA in 100 lines — fine-tuning without the GPU bill" | Custom extraction tuning |
| 07 | RAG fundamentals | Resume/JD RAG v1 (chunk + embed + retrieve) | Not started | No | "Building RAG over 1,000 resumes — what worked and what didn't" | Resume/JD Q&A v1 |
| 08 | Production RAG | RAG v2 with rewrite, rerank, guardrails | Not started | No | "From toy RAG to production RAG — 5 changes that mattered" | Recruiter-safe Q&A |
| 09 | Agents + tools | Recruiter assistant agent (tool calling) | Not started | No | "I built an AI recruiter agent — here's what it can and can't do" | Recruiter assistant v1 |
| 10 | MCP + memory | Agent with memory + 1 MCP server integration | Not started | No | "MCP in 1 hour — connecting my agent to real tools" | Recruiter assistant v2 |
| 11 | Evals + LLM-as-judge | LLM judge for candidate answers | Not started | No | "LLM-as-judge — why it works, when it doesn't, and how I tested it" | Interview answer scoring |
| 12 | Reasoning models | Hiring decision: reasoning vs non-reasoning model | Not started | No | "When reasoning models actually help — a real comparison on hiring decisions" | Recommendation engine |
| 13 | Multimodal / CLIP | Image-text similarity demo | Not started | No | "CLIP for hiring? Exploring multimodal evaluation" | Future: video/portfolio analysis |
| 14 | Diffusion | Tiny text-to-image experiment + notes | Not started | No | "Diffusion vs LLMs — why one writes and the other paints" | Generative AI breadth |
| 15 | Capstone | HireLn AI Interview Intelligence System | Not started | No | "16 weeks of AI engineering — the capstone I built" | Full HireLn AI MVP |
| 16 | Production readiness | Capstone hardened, monitored, README'd | Not started | No | "How I made my AI capstone production-ready — checklist included" | Shipped product foundation |

---

## Aggregate metrics (update monthly)

| Metric | Target by Week 16 | Current |
|--------|-------------------|---------|
| Public GitHub repos | 16 + 1 capstone | 0 |
| LinkedIn posts | 16 + 1 wrap-up | 0 |
| Hours studied | ~224 | 0 |
| Books finished/skimmed | 6+ | 0 |
| Demos recorded | 4+ (weeks 7, 9, 11, 15) | 0 |

---

## Definition of "GitHub-ready"

A weekly artifact is GitHub-ready when:

- [ ] `code/README.md` explains setup, run, expected output.
- [ ] `requirements.txt` or `pyproject.toml` exists.
- [ ] One sample input + expected output committed.
- [ ] No secrets, no API keys, `.env.example` if needed.
- [ ] At least one screenshot or sample output in the README.
- [ ] Tagged commit: `git tag week-XX-done`.

---

## LinkedIn post template

> **Week N — [Concept]**
>
> What I built this week: [1 sentence].
>
> Biggest insight: [1 sentence].
>
> One thing I got wrong: [1 sentence].
>
> Code: [link]. Notes: [link].
>
> Building toward [HireLn capability].

Keep it ≤ 150 words. Add 1 image (diagram or screenshot).
