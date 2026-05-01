# Books & Resources — What to Read, When, and How Deep

The full reading map for the 16 weeks. Not everything needs to be read cover-to-cover — depth column tells you how to read each one.

---

## Master table

| # | Resource | What to use it for | Weeks | Primary / Optional | Depth |
|---|----------|--------------------|-------|--------------------|-------|
| 1 | **Build a Large Language Model From Scratch** — Sebastian Raschka | Implement attention, transformer blocks, mini-GPT, fine-tuning by hand | 1, 2, 3, 4, 5, 6 | Primary | Read every line, type every code block |
| 2 | **Hands-On Large Language Models** — Jay Alammar & Maarten Grootendorst | Practical patterns for tokenization, embeddings, RAG, agents, prompting | 2, 7, 8, 9, 10, 13 | Primary | Read deeply, run notebooks |
| 3 | **AI Engineering** — Chip Huyen | Production AI: lifecycle, evals, costs, deployment, agents | 5, 6, 8, 9, 11, 12, 16 | Primary | Read deeply, summarize each chapter |
| 4 | **Designing Machine Learning Systems** — Chip Huyen | ML systems thinking — monitoring, data, deployment | 11, 16 | Optional | Skim relevant chapters; deep read for week 16 |
| 5 | **Hugging Face LLM Course** | Free, code-first, transformers ecosystem | 2, 3, 4, 6, 7, 13 | Primary | Run every notebook |
| 6 | **Official MCP documentation** ([modelcontextprotocol.io](https://modelcontextprotocol.io)) | Build agent tool integrations | 10 | Primary | Read all top-level docs, build one server |
| 7 | **LangGraph / LangChain documentation** | Agent orchestration, memory, multi-step flows | 9, 10, 15 | Primary (LangGraph) / Optional (LangChain) | LangGraph: deep. LangChain: reference only |
| 8 | **Generative Deep Learning** — David Foster | GANs, diffusion, multimodal generative models | 13, 14 | Primary | Read the diffusion + multimodal chapters |
| 9 | **Jay Alammar's visual blog** ([jalammar.github.io](https://jalammar.github.io)) | Visual intuition for transformers, attention, BERT, GPT | 2, 3, 4 | Primary | Read all transformer/attention posts |

---

## Per-week mapping

| Week | Topic | Primary resources |
|------|-------|-------------------|
| 1 | Neural networks basics | Raschka Ch. 1–2, 3Blue1Brown NN series |
| 2 | Tokenization, embeddings, attention | Raschka Ch. 2–3, Hands-On Ch. 1–2, Jay Alammar "Illustrated Transformer" |
| 3 | Transformer internals | Raschka Ch. 3, Jay Alammar "Illustrated GPT-2", HF Transformers chapter |
| 4 | Causal transformer + Mini GPT | Raschka Ch. 4–5, Karpathy "Let's build GPT" video |
| 5 | LLM lifecycle, training, eval | Raschka Ch. 6–7, AI Engineering Ch. 1–3 |
| 6 | Optimization, fine-tuning, LoRA | Raschka Ch. 7, AI Engineering Ch. 7, HF PEFT docs |
| 7 | RAG fundamentals | Hands-On Ch. 8, AI Engineering Ch. 6 |
| 8 | Production RAG | Hands-On Ch. 8, AI Engineering Ch. 6, blog: "Retrieval that works" |
| 9 | Agents + tool calling | Hands-On Ch. 7, AI Engineering Ch. 6, LangGraph docs |
| 10 | Context engineering, MCP, memory | MCP docs, LangGraph memory docs, AI Engineering Ch. 6 |
| 11 | Evals + LLM-as-judge | AI Engineering Ch. 4, DMLS Ch. 8 |
| 12 | Reasoning models | AI Engineering Ch. 5, OpenAI o-series + Anthropic extended thinking docs |
| 13 | Multimodal / CLIP | Hands-On Ch. 9, Generative DL Ch. on multimodal, OpenAI CLIP paper (skim) |
| 14 | Diffusion models | Generative DL Ch. on diffusion, Lilian Weng's diffusion blog |
| 15 | Capstone | All of the above — re-reference as needed |
| 16 | Production readiness | DMLS Ch. 7–9, AI Engineering Ch. 8–10 |

---

## How to read books at this pace

**Rule:** ~35 min of reading per day = ~10–15 pages of dense ML text, or one HF course section.

### "Type-it-out" books (Raschka, Generative DL)
- Read with a Jupyter notebook open.
- Type every code block. No copy-paste. Friction is the point.
- When the math gets thick, read once, sketch on paper, read again.

### "Conceptual" books (Huyen × 2)
- One chapter ≈ one week.
- After reading, write a 100-word summary in your `notes.md`. If you can't, you didn't read it.
- Re-read the summaries before the capstone (week 15).

### "Reference" docs (HF, MCP, LangGraph)
- Don't read linearly. Open them on the build day, find the page that unblocks you.
- Bookmark the 5–10 pages you use most.

---

## Optional but recommended supplements

| Resource | Why |
|----------|-----|
| Andrej Karpathy — "Neural Networks: Zero to Hero" YouTube series | Best from-scratch ML videos in existence. Pair with Weeks 1–4. |
| 3Blue1Brown "Neural Networks" series | Visual intuition for backprop. Perfect for Week 1. |
| Lilian Weng's blog (lilianweng.github.io) | Best survey-style posts on agents, diffusion, RLHF. |
| Sebastian Raschka's newsletter (Ahead of AI) | Stay current on new techniques during weeks 7–16. |
| OpenAI / Anthropic / Google cookbooks | Patterns for prompting, agents, evals — bookmark them. |

---

## What NOT to do

- ❌ Don't read 5 books in parallel. Stick to 1 primary + 1 reference per week.
- ❌ Don't try to finish books — finish *weeks*. Books are tools.
- ❌ Don't watch tutorials in place of building. Watching ≠ knowing.
- ❌ Don't buy more books before week 8. You already have enough.
