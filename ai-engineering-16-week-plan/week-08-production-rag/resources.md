# Week 8 — Resources

## Primary reading
- **Hands-On LLMs Ch. 8** (advanced RAG: rewriting, rerank, eval).
- **AI Engineering Ch. 6** (production RAG, retrieval eval, safety).
- **HyDE paper** (Gao et al., 2022) — read intro + method.
- **OWASP LLM Top 10** (owasp.org/www-project-top-10-for-large-language-model-applications/).

## Secondary reading
- **`rank_bm25` README** for BM25 quickstart.
- **bge-reranker model card** on Hugging Face.
- **Anthropic — "Defending against indirect prompt injection"** blog.
- **Cohere Rerank docs** (alternative hosted reranker).

## Optional
- **Ragas** (`docs.ragas.io`) for RAG eval framework — preview week 11.
- **Presidio** docs for PII detection.
- **Pinecone "RAG cookbook"**.

## Code references
- `rank_bm25.BM25Okapi` example.
- `sentence-transformers` `CrossEncoder` for reranking.
- Anthropic message API with system prompt separation.

## Search terms
- "reciprocal rank fusion RAG"
- "query rewriting RAG"
- "HyDE retrieval"
- "cross-encoder reranker latency"
- "indirect prompt injection defense"
- "RAG hit rate at k"
- "faithfulness evaluation LLM"
