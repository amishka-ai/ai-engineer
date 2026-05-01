# Week 7 Notes — RAG Fundamentals

## Concept summary

> 5 sentences explaining RAG to a smart non-AI engineer.

...

---

## My explanation in simple words

### RAG pipeline (one paragraph)
Ingest: chunk → embed → store. Retrieve: query → embed → top-k. Answer: top-k context + question → LLM → response.

### Chunking strategies
| Strategy | When to use |
|----------|-------------|
| Fixed-size | Simple, baseline |
| Recursive (by paragraph/sentence) | Better semantic boundaries |
| Semantic (embedding-based splits) | Best quality, more compute |
| Document-aware (sections from resumes) | When format is known |

### Vector DB choices
| DB | When to pick |
|----|--------------|
| Chroma | Local prototyping, easy |
| Qdrant | Mid-scale, good filters, open source |
| pgvector | Already on Postgres |
| FAISS | Library, no server, ultimate speed |
| Pinecone / Weaviate | Managed, multi-tenant |

### ANN (HNSW) intuition
- Build layered "small world" graph.
- Search top-down through layers.
- Logarithmic average search cost.

---

## Diagrams to draw

- [ ] Full RAG pipeline.
- [ ] Chunk overlap visualization.
- [ ] HNSW graph layers.
- [ ] Latency breakdown: embed + search + LLM.

---

## Key terms

| Term | One-line definition |
|------|---------------------|
| Chunking | Splitting documents into retrievable pieces |
| Embedding | Vector representation of a chunk |
| Vector DB | DB optimized for nearest-neighbor search |
| Top-K | Number of chunks retrieved per query |
| ANN | Approximate Nearest Neighbor — fast, fuzzy match |
| HNSW | Graph-based ANN structure |
| IVF | Cluster-based ANN structure |
| Reranker | Cross-encoder that reorders top-K with full attention |
| Grounded | Answer demonstrably tied to retrieved chunks |
| Hallucination | Plausible answer not supported by retrieved context |

---

## Confusing points

- [ ] When to use overlapping chunks?
- [ ] How big is "too big" for a chunk?
- [ ] Why do small embedding models often beat big ones for retrieval?

---

## How this applies to HireLn

- HireLn Resume/JD Q&A is RAG, full stop.
- Filtering by `candidate_id` is critical — you don't want a question about Alice answered with Bob's resume.
- Answer must cite the chunk so recruiters can verify.

---

## Interview-style questions

1. Walk me through a RAG query end-to-end.
2. Why retrieve at all if you have long context?
3. How would you evaluate retrieval quality?
4. When does fixed-size chunking fail?
5. HNSW vs IVF — when do you pick each?
6. How do you handle multi-document Q&A (vs single-document)?
7. What's the difference between RAG and tool calling? (Preview week 9.)

---

## End-of-week reflection

**What clicked:** ...
**Still fuzzy:** ...
**Score 1–5:** ___
