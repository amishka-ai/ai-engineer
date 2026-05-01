# HireLn Application Map

Every week's learning maps to a specific HireLn product capability. By Week 16, the weekly artifacts plug together into the full HireLn AI stack.

---

## HireLn — what it is

HireLn is an AI interview platform that helps recruiters and hiring managers:
1. Parse and understand resumes & job descriptions.
2. Match candidates to jobs intelligently.
3. Generate role-specific interview questions.
4. Score candidate answers with explainable AI.
5. Produce hiring recommendations with evidence.
6. Eventually: analyze video interviews and portfolios.

This plan builds those capabilities one week at a time.

---

## Week → Capability map

| Week | Concept | HireLn capability | Concrete feature you can ship |
|------|---------|-------------------|-------------------------------|
| 01 | Neural network basics | Foundational understanding | None directly — earns the right to build the rest |
| 02 | Tokenization & embeddings | Resume + JD parsing/matching | "Top 10 candidates for this JD" embedding-based search |
| 03 | Transformer internals | Model debugging | Better prompts because you understand attention |
| 04 | Mini-GPT / generation | Interview question generation | Generate 5 questions from a resume + JD pair |
| 05 | LLM lifecycle + eval | Reliability for recruiters | Eval dataset for resume parser quality |
| 06 | Fine-tuning + LoRA | Domain customization | Fine-tune extractor on HireLn's own resume schema |
| 07 | RAG fundamentals | Resume/JD Q&A | "Ask anything about a candidate" v1 |
| 08 | Production RAG | Safer recruiter Q&A | Rerank, query rewrite, guardrails for compliance |
| 09 | Agents + tool calling | Recruiter assistant | Agent that can search, summarize, schedule |
| 10 | MCP + memory | Connected recruiter assistant | Agent with calendar + ATS + notes via MCP |
| 11 | Evals + LLM-as-judge | Candidate answer scoring | Score answers with rubric + explanation |
| 12 | Reasoning models | Hiring recommendation | Reasoning model produces recommendation + evidence |
| 13 | Multimodal / CLIP | Video interview analysis | Tag clips by topic; portfolio image search |
| 14 | Diffusion | Generative breadth | Future: avatar generation, asset creation |
| 15 | Capstone | End-to-end MVP | Full HireLn AI pipeline as a single demo |
| 16 | Production readiness | Shipped MVP | Monitored, evaluated, documented HireLn AI core |

---

## How weekly artifacts plug into the capstone

```
                       ┌─────────────────────────────┐
                       │   HireLn Capstone (Week 15)  │
                       └──────────────┬──────────────┘
                                      │
   ┌──────────────────────────────────┼──────────────────────────────────┐
   ▼                                  ▼                                  ▼
[Resume parsing]               [Candidate matching]               [Recruiter agent]
 W2 tokenization                 W2 embeddings                     W9 agent
 W6 fine-tuning                  W7 RAG                            W10 MCP + memory
 W5 evals                        W8 production RAG                 W11 LLM-as-judge
                                                                   W12 reasoning
```

Every week deposits one Lego brick. Week 15 snaps them together.

---

## HireLn-specific data you'll use throughout

Prepare these once (early in week 2) and reuse across all weeks:

- **5 sample resumes** (varying seniority, roles, formats — PDF + TXT)
- **5 sample job descriptions** (across the same roles)
- **20 sample interview questions** with "good" / "bad" candidate answers
- **1 sample candidate transcript** (for video / multimodal weeks)

Store these in a top-level `data/hireln-samples/` folder you create during Week 2. Treat them as your fixed test set so you can compare progress week over week.

> ⚠️ Use synthetic / public data, never real candidate data. Never commit PII.

---

## Anti-feature creep guardrails

It's tempting to over-build HireLn during this study plan. Don't.

- Each weekly artifact should be **a working component**, not a polished feature.
- Save productization for Week 15 (capstone) and Week 16 (hardening).
- Every "wouldn't it be cool if HireLn also..." idea goes into a `hireln-backlog.md` file, not into this week's code.

Goal: **finish the 16 weeks**, end with a strong foundation, *then* turn it into a real product.
