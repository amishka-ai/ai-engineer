# Week 16 — Code

## What lives here

- All week-16 changes happen **in the capstone repo from week 15**, not a fresh folder.
- This `code/` folder contains:
  - `dashboard.py` — tiny observability dashboard reading the audit log.
  - `eval/run_full.py` — one-command eval against the golden set.
  - `next-steps.md` — 3-month roadmap.
  - `architecture.png` (or `.svg`) — final diagram.
  - `linkedin-final.md` — wrap-up post draft.

---

## Setup

(Continue from week-15 capstone env; add):

```bash
pip install tenacity structlog streamlit
```

---

## How to run

```bash
# Run dashboard
streamlit run dashboard.py

# Run full eval pipeline
python eval/run_full.py --golden ../../week-05-llm-lifecycle-training-evaluation/code/eval_dataset.json
```

---

## Expected output

| Script | Expected |
|--------|----------|
| `dashboard.py` | Streamlit page showing latency / cost / judge-score / decision distributions from audit log. |
| `eval/run_full.py` | Per-flow accuracy + judge scores; report saved to `runs/<timestamp>/`. |

---

## How to document results

- Update the **capstone README** with sections:
  - Hero paragraph + diagram.
  - 6 flows.
  - Architecture.
  - Costs (model + ~$/decision).
  - Reliability (retries / timeouts / fallback).
  - Eval results table.
  - Roadmap.
  - Author / journey.

---

## HireLn relevance

This is the moment HireLn AI v0 becomes presentable. From here, you decide: keep iterating, pitch, or step into a new AI-engineer role with this as your portfolio.
