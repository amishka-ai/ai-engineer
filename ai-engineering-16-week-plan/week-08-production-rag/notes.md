# Week 8 Notes — Production RAG

## Concept summary

> 5 sentences: what changes between toy RAG and production RAG.

...

---

## My explanation in simple words

### Query rewriting
- Why: user queries are noisy/short. Rewrite them into precise, search-friendly forms.
- Risk: rewriter hallucinates info not in the original.

### HyDE
- Generate a fake "ideal answer", embed it, retrieve. Often better than embedding the question directly.

### Reranker
- Bi-encoder retrieval is fast but coarse. Cross-encoder rerank (over the top-50) is slow but precise. Combine.

### Hybrid retrieval
- BM25 (keyword) + dense (semantic) → reciprocal rank fusion. Each catches what the other misses.

### Guardrails
- Input: max length, language detection, prompt injection signals.
- Output: PII scrub, off-topic refusal, no system-prompt leakage.

### Prompt injection (OWASP LLM01)
- Direct: malicious user input.
- Indirect: malicious content in retrieved docs.
- Defense: separate user input from system instructions, validate retrieved content.

---

## Diagrams to draw

- [ ] v1 RAG vs v2 RAG (added stages highlighted).
- [ ] Reciprocal rank fusion math.
- [ ] HyDE flow.
- [ ] Prompt injection attack tree.

---

## Key terms

| Term | One-line definition |
|------|---------------------|
| Query rewriting | Reformulate user query for retrieval |
| HyDE | Generate fake answer → embed → retrieve |
| Reranker | Cross-encoder reordering retrieved chunks |
| Hybrid | BM25 + dense combined |
| RRF | Reciprocal Rank Fusion — common combiner |
| Hit-rate@k | % of queries where ground truth is in top-k |
| MRR | Mean reciprocal rank of correct chunk |
| Faithfulness | Answer is supported by retrieved context |
| Guardrails | Pre/post checks on inputs/outputs |
| Prompt injection | Adversarial inputs that hijack model behavior |

---

## Confusing points

- [ ] When does HyDE *not* help?
- [ ] How do you size the rerank pool (top-50? top-100?)
- [ ] Does intent classification belong inside or outside the agent? (Preview week 9.)

---

## How this applies to HireLn

- Recruiter queries are messy ("Anyone in NY who can do system design?"). Rewriting + intent classification handles them.
- Compliance: PII scrub is non-negotiable. Outputs must not leak phone numbers/emails.
- Reranker on candidate matching dramatically improves the "right person at top of list" experience.

---

## Interview-style questions

1. How does HyDE work, and when does it shine?
2. Walk me through the rerank stage and its tradeoffs.
3. Hybrid retrieval — why combine BM25 and dense?
4. How do you defend against indirect prompt injection in RAG?
5. How would you measure faithfulness in production?
6. When should the system refuse?
7. What's reciprocal rank fusion vs weighted sum?

---

## End-of-week reflection

**What clicked:** ...
**Still fuzzy:** ...
**Score 1–5:** ___
