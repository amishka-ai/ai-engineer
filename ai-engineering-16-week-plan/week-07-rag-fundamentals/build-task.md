# Week 7 Build Task — Resume/JD RAG v1

## Problem statement

Build an end-to-end RAG system over your HireLn samples that lets a recruiter ask natural-language questions about a candidate or JD, and get cited, grounded answers.

---

## Inputs

- 5+ resumes (txt or PDF) and 5+ JDs from `data/hireln-samples/` (created in week 2).
- A natural-language question.

---

## Outputs

- Local vector DB (Chroma) with chunked + embedded resumes/JDs.
- A CLI:
  - `python ask.py --candidate "Alice" --question "..."` → grounded answer with citations.
  - `python ask.py --jd "Senior Backend Engineer" --question "..."` → answer about the JD.
- 5 saved demo Q&A pairs in `demo.md`.

---

## Tech stack suggestion

- `chromadb` (local, no server needed).
- `sentence-transformers` (`bge-small-en-v1.5` or `BAAI/bge-base-en-v1.5`).
- `pypdf` for PDF resumes (optional).
- `anthropic` or `openai` SDK for the answer LLM.
- `langchain-text-splitters` (just for splitters; not the full LangChain).

---

## Step-by-step implementation plan

### Day 1 — RAG concepts
- Read Hands-On Ch. 8 + AI Engineering Ch. 6.
- Sketch the full pipeline.

### Day 2 — Chunking experiments
- Implement 2 chunkers: fixed-size (e.g., 500 chars, 50 overlap) and recursive.
- Compare chunk counts and content boundaries on a sample resume.

### Day 3 — Ingestion
- `ingest.py`:
  - Loop over files.
  - Chunk → embed → upsert to Chroma with metadata (`candidate_id`, `section`, `source_file`).
- Run on samples.

### Day 4 — Retrieval
- `retrieve.py`:
  - `retrieve(query, k=5, filters={...})`.
  - Print top-k chunks with scores.

### Day 5 — Q&A
- `ask.py`:
  - Compose prompt: "Answer based ONLY on the following context. If not present, say so. Cite chunk IDs."
  - Run against an LLM.
  - Print answer + citations.

### Day 6 — Demo + polish
- Build 5 demo Q&A pairs. Save outputs in `demo.md`.
- Add CLI flags: `--candidate`, `--jd`, `--top-k`.

### Day 7 — Reflect & ship
- Tag `week-07-done`. Update tracker. LinkedIn post.

---

## Acceptance criteria

- [ ] `ingest.py` populates Chroma without errors.
- [ ] `retrieve.py` returns top-k chunks correctly filtered by metadata.
- [ ] `ask.py` returns grounded answers with citations.
- [ ] 5 demo Q&A pairs saved.
- [ ] Latency logged for each stage (embed, search, LLM).

---

## Stretch goals

- Add hybrid search: BM25 + dense.
- Add a basic eval: 10 questions with ideal answers; compute hit-rate@k.
- Add a Streamlit UI.
- Persist Chroma to disk; reload across runs.
- Add "list candidates with X" support via metadata aggregation.

---

## How to make it portfolio-ready

- Record a 60-second Loom of the CLI in action.
- Include `demo.md` with 5 well-chosen Q&A pairs.
- Show the citation feature prominently — that's what makes RAG trustworthy.
- HireLn relevance: this is **the first user-facing AI feature**. Week 8 makes it production-grade.
