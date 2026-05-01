# Week 8 — Production RAG

## Learning objective

By end of week, you can: take a toy RAG system from week 7 and make it production-grade with query rewriting, reranking, intent classification, guardrails, and prompt-injection defenses. You can measure retrieval quality and explain why each addition helps.

---

## Concepts to understand

- Query rewriting / expansion
- HyDE (Hypothetical Document Embeddings)
- Reranking (cross-encoder, e.g., `bge-reranker-base`, Cohere Rerank)
- Hybrid retrieval (BM25 + dense)
- Intent classification & routing
- Guardrails: input validation, output filtering, refusal patterns
- Prompt injection — direct & indirect; defenses
- Retrieval evaluation: hit-rate@k, MRR, nDCG, faithfulness, answer relevance

---

## Concept → Resource → Build

| Concept | Resource | Build action |
|---------|----------|--------------|
| Query rewriting | Hands-On Ch. 8; AI Engineering Ch. 6 | LLM rewrites query before retrieval |
| HyDE | HyDE paper + blog | Implement HyDE retrieval; compare |
| Reranking | `bge-reranker` docs | Add cross-encoder rerank stage |
| Hybrid search | Chroma + BM25 | Combine BM25 with dense retrieval |
| Intent + routing | AI Engineering Ch. 6 | Classify query → route to handler |
| Guardrails | AI Engineering Ch. 6; OWASP LLM Top 10 | Implement input filter + output filter |
| Prompt injection | OWASP LLM01 | Test 5 attacks; add defenses |
| Retrieval eval | AI Engineering Ch. 4/6 | Hit-rate@k + faithfulness eval |

---

## Daily 2-hour schedule

See [`daily-plan.md`](./daily-plan.md).

---

## Weekly deliverable

A **HireLn Resume/JD Q&A v2** with:
- Query rewriter step.
- Reranker step.
- Hybrid retrieval (BM25 + dense).
- Guardrails on input + output.
- A retrieval eval report comparing v1 (week 7) vs v2 (this week) on the same 10-question test set.

---

## HireLn application

This is what makes RAG safe for recruiters:
- Compliance: no leaked PII, no off-topic answers.
- Accuracy: rerank improves precision dramatically.
- Trust: grounded citations + refusal when not answerable.

---

## Definition of done

- [ ] Query rewrite + rerank both wired in.
- [ ] BM25 + dense hybrid in place.
- [ ] At least 3 guardrails implemented (input length cap, prompt injection check, output PII scrub).
- [ ] Eval report shows v2 outperforms v1 on hit-rate@5 and faithfulness.
- [ ] 5 prompt injection test cases documented.
- [ ] LinkedIn draft.

---

## Common mistakes to avoid

- ❌ Adding a reranker that's slower than the LLM call. Measure latency.
- ❌ Letting the rewriter add information not in the original query.
- ❌ Hardcoded refusal messages that leak prompt details.
- ❌ Treating prompt injection as a one-off — assume adversarial users.
- ❌ Evaluating only correctness; ignoring faithfulness (= hallucination).

---

## Portfolio artifact this week

- **GitHub-ready artifact:** `rag_v2/` package with rewrite → hybrid retrieve → rerank → guardrails → answer + `eval/eval_v1_vs_v2.md` (hit-rate@5, MRR, faithfulness) + `injection_tests.md` documenting 5 attacks.
- **LinkedIn post hook:** *"From toy RAG to production RAG — 5 changes that moved hit-rate@5 from X% to Y%, plus the prompt-injection attack that nearly worked."*
- **Demo evidence to capture:** v1-vs-v2 metrics table + one prompt-injection attempt + the system's defended response + per-stage latency breakdown.
- **Builds on:** Week 7 RAG.
- **Feeds into:** Week 9 (the recruiter agent calls this hardened RAG, not the toy one).

---

## Reflection questions

1. When does HyDE outperform direct embedding-based retrieval?
2. Why does a cross-encoder reranker beat bi-encoder retrieval on precision?
3. How would you A/B test hybrid retrieval vs dense-only?
4. What's the difference between direct and indirect prompt injection?
5. How do you measure faithfulness without humans in the loop?
6. What's intent classification's place in a production RAG?
7. When should the system refuse to answer vs answer with caveats?
