# Week 8 — Code

## What lives here

- `rag_v2/` — production-grade RAG package.
  - `rewrite.py` — LLM query rewriter.
  - `retrieve.py` — hybrid retrieval (BM25 + dense + RRF).
  - `rerank.py` — cross-encoder reranker.
  - `guardrails.py` — input + output filters.
  - `pipeline.py` — orchestrates all stages.
- `eval/eval_questions.json` — 10 ground-truth queries.
- `eval/run_eval.py` — runs v1 + v2 on the same queries.
- `eval/eval_v1_vs_v2.md` — comparison report.
- `injection_tests.md` — 5 injection attempts + defenses.

---

## Setup

```bash
cd code
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

`requirements.txt`:
```
chromadb
sentence-transformers
rank_bm25
anthropic
openai
presidio-analyzer
presidio-anonymizer
spacy
rich
python-dotenv
```

```bash
python -m spacy download en_core_web_sm  # for Presidio
```

---

## How to run

```bash
# Run v2 end-to-end
python -m rag_v2.pipeline --candidate alice --question "Has Alice led teams?"

# Eval comparison
python eval/run_eval.py --eval-set eval/eval_questions.json
```

---

## Expected output

| Script | Expected |
|--------|----------|
| `pipeline.py` | Logs each stage; final answer with citations. |
| `run_eval.py` | Side-by-side metrics: hit-rate@5, MRR, faithfulness for v1 vs v2. |

---

## How to document results

- Embed v1-vs-v2 metric table in this README.
- Show one example query trace through every stage.
- Document each injection attempt + how it was blocked.

---

## HireLn relevance

This is **HireLn Resume/JD Q&A v2 — production-ready**. Recruiter-facing. Compliant. Audited. From here, week 9 wraps it in an agent.
