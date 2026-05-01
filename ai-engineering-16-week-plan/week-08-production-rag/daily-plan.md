# Week 8 — Daily Plan (2 hours/day)

## Day 1 — Eval set + plan
- **Concept (20):** Read AI Engineering Ch. 6 (RAG eval).
- **Reading (35):** Hands-On Ch. 8 (advanced RAG).
- **Build (55):** Build `eval_questions.json` (10 questions, ideal answers, ideal chunks).
- **Reflection (10):** What's the hardest question?

## Day 2 — Query rewriting + HyDE
- **Concept (20):** Watch a "query rewriting RAG" demo.
- **Reading (35):** HyDE paper + Hands-On Ch. 8 rewriting section.
- **Build (55):** Implement `rewrite.py`. Compare retrieval before/after.
- **Reflection (10):** Note 1 case where rewriting hurt.

## Day 3 — Hybrid retrieval
- **Concept (20):** Read "BM25 + dense" blog.
- **Reading (35):** AI Engineering Ch. 6 (retrieval).
- **Build (55):** Add BM25 index. Implement RRF combiner.
- **Reflection (10):** Where did BM25 catch what dense missed?

## Day 4 — Reranker
- **Concept (20):** Skim cross-encoder vs bi-encoder explainer.
- **Reading (35):** `bge-reranker` README.
- **Build (55):** Rerank top-50 → top-5. Measure latency.
- **Reflection (10):** Latency cost vs precision gain.

## Day 5 — Guardrails + injection
- **Concept (20):** Read OWASP LLM Top 10 — LLM01 Prompt Injection.
- **Reading (35):** AI Engineering Ch. 6 (safety).
- **Build (55):** Input filter, output PII scrub. Run 5 injection attacks. Document.
- **Reflection (10):** Which attack was hardest to defend?

## Day 6 — Eval v1 vs v2
- **Concept (20):** Skim "RAG eval metrics" blog.
- **Reading (35):** AI Engineering Ch. 4 (eval metrics).
- **Build (55):** Run both pipelines on `eval_questions.json`. Build comparison table.
- **Reflection (10):** Where is v2 worse than v1? (There's usually somewhere.)

## Day 7 — Review & portfolio
- **Concept (20):** Self-test reflection questions.
- **Reading (35):** Skim AI Engineering Ch. 6 (preview agents — week 9).
- **Build (55):** Tag `week-08-done`. Update tracker. Loom recording.
- **Reflection (10):** LinkedIn draft — show before/after numbers.
