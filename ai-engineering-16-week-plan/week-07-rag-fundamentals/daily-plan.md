# Week 7 — Daily Plan (2 hours/day)

## Day 1 — RAG overview
- **Concept (20):** Skim Hands-On Ch. 8 intro.
- **Reading (35):** AI Engineering Ch. 6 (RAG section).
- **Build (55):** Sketch full RAG pipeline. Decide on tech stack. Set up env.
- **Reflection (10):** What problem does RAG solve that prompting alone doesn't?

## Day 2 — Chunking
- **Concept (20):** Read "chunking strategies" blog (Pinecone or Chroma).
- **Reading (35):** Hands-On Ch. 8 (chunking section).
- **Build (55):** Implement 2 chunkers. Compare on a sample resume.
- **Reflection (10):** Which boundary cuts hurt readability most?

## Day 3 — Ingestion
- **Concept (20):** Skim Chroma quickstart.
- **Reading (35):** Hands-On Ch. 8 (vector store setup).
- **Build (55):** `ingest.py` — chunk + embed + upsert with metadata.
- **Reflection (10):** Check DB count. Sanity-check one stored chunk.

## Day 4 — Retrieval
- **Concept (20):** Read "ANN vs exact" blog.
- **Reading (35):** FAISS / HNSW intro blog.
- **Build (55):** `retrieve.py` — top-k by query, with filters. Print results.
- **Reflection (10):** Did top-k for "Python" return Python-relevant chunks?

## Day 5 — Q&A
- **Concept (20):** Read "grounded generation" blog.
- **Reading (35):** Hands-On Ch. 8 (answer generation).
- **Build (55):** `ask.py` — compose prompt, call LLM, parse, cite.
- **Reflection (10):** Did the model refuse when answer wasn't in context?

## Day 6 — Demo + polish
- **Concept (20):** Skim "RAG evaluation" intro (we cover deeply week 8).
- **Reading (35):** AI Engineering Ch. 6 (RAG eval).
- **Build (55):** Build 5 demo Q&A. Save outputs. Polish CLI.
- **Reflection (10):** What questions broke the system?

## Day 7 — Review & portfolio
- **Concept (20):** Self-test reflection questions.
- **Reading (35):** Skim Hands-On Ch. 8 (preview week 8 advanced techniques).
- **Build (55):** Tag `week-07-done`. Push. Update tracker. Loom recording (optional).
- **Reflection (10):** LinkedIn draft — show a real Q&A from your demo.
