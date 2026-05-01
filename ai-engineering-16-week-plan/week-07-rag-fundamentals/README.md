# Week 7 — RAG Fundamentals

## Learning objective

By end of week, you can: explain the RAG pipeline end-to-end, build a working RAG system over resumes & JDs, and answer questions about candidate profiles using retrieved context. This is HireLn's first user-facing AI feature.

---

## Concepts to understand

- Document chunking (fixed-size, semantic, recursive)
- Embeddings (recap from week 2 + production-grade choices)
- Vector databases (FAISS, Chroma, Qdrant, pgvector)
- Similarity search (dot, cosine, Euclidean)
- Approximate Nearest Neighbor (ANN) search
- HNSW (Hierarchical Navigable Small World)
- IVF (Inverted File Index)
- Re-ranking (cross-encoders) — preview for week 8

---

## Concept → Resource → Build

| Concept | Resource | Build action |
|---------|----------|--------------|
| RAG overview | Hands-On Ch. 8; AI Engineering Ch. 6 | Sketch the full pipeline |
| Chunking | Hands-On Ch. 8 | Implement 3 chunkers; compare |
| Embeddings | Hands-On Ch. 2 (recap) | Use `bge-small-en-v1.5` or `all-MiniLM-L6-v2` |
| Vector DB | Chroma / Qdrant docs | Set up local Chroma; ingest resumes/JDs |
| ANN, HNSW, IVF | FAISS docs / blog post | Read; understand the time/quality tradeoff |
| Q&A over retrieved | Hands-On Ch. 8 | Build `ask_resume.py` CLI |

---

## Daily 2-hour schedule

See [`daily-plan.md`](./daily-plan.md).

---

## Weekly deliverable

A working **HireLn Resume/JD Q&A** pipeline:
- `ingest.py` — chunk + embed + store resumes & JDs in Chroma.
- `retrieve.py` — query → top-k chunks.
- `ask.py` — query → retrieve → LLM answers grounded in retrieved context.
- A CLI demo: `python ask.py --candidate "Jane Doe" --question "Has Jane led teams?"`
- A 5-question demo set with screenshots / output.

---

## HireLn application

This is **HireLn Resume/JD Q&A v1**. Recruiters will be able to ask questions like:
- "Does this candidate have FastAPI experience?"
- "Summarize the JD's must-have skills."
- "Which 3 candidates have LLM production experience?"

---

## Definition of done

- [ ] Vector DB has 5+ resumes + 5+ JDs ingested.
- [ ] `ask.py` returns answers grounded in retrieved chunks.
- [ ] Citation shown: which chunk(s) the answer came from.
- [ ] 5 demo Q&A pairs documented.
- [ ] You can describe the latency breakdown (embed + search + LLM).
- [ ] LinkedIn draft.

---

## Common mistakes to avoid

- ❌ One big chunk per document. Chunking matters; experiment.
- ❌ No metadata. Store `candidate_id`, `section_type`, `source_file`.
- ❌ Top-k too small. Start at k=5–10, narrow with reranking later (week 8).
- ❌ Asking the LLM to answer without including retrieved context. (Common bug.)
- ❌ Confusing context length with chunk size — they're related but different.

---

## Portfolio artifact this week

- **GitHub-ready artifact:** `ask.py` CLI returning grounded answers with chunk-level citations over your resume/JD corpus + a populated local Chroma DB + `demo.md` with 5 carefully chosen Q&A pairs (including one expected refusal).
- **LinkedIn post hook:** *"Building RAG over resumes — what worked, what didn't, and the chunk size that mattered most."*
- **Demo evidence to capture:** terminal recording (or Loom) of 3 questions across 2 candidates + per-stage latency breakdown (embed / search / LLM).
- **Builds on:** Week 2 embeddings + Week 5 evals (you should evaluate retrieval quality, even crudely).
- **Feeds into:** Week 8 (production RAG hardens this) and Week 9 (agent calls `ask_resume` as a tool).

---

## Reflection questions

1. Why retrieve at all — why not just stuff the whole resume into the prompt?
2. How does chunking affect retrieval quality?
3. What's the difference between exact and approximate nearest neighbor?
4. When would you pick Chroma vs Qdrant vs pgvector?
5. What's HNSW doing under the hood?
6. How would you evaluate RAG retrieval quality?
7. What HireLn questions does this NOT yet answer well, and why?
