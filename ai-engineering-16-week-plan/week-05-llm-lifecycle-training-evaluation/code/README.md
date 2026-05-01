# Week 5 — Code

## What lives here

- `eval_dataset.json` — 30 hand-labeled examples (15 resumes, 15 JDs).
- `schemas.py` — Pydantic schemas for resume / JD outputs.
- `eval_harness.py` — load dataset, prompt model, parse, score.
- `runs/` — saved model outputs (one folder per model run).
- `eval_report.md` — accuracy table + failure analysis.
- `lifecycle.md` — your own summary of LLM lifecycle (lives in week folder, but linked here).

---

## Setup

```bash
cd code
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

cp .env.example .env  # add ANTHROPIC_API_KEY or OPENAI_API_KEY
```

`requirements.txt`:
```
anthropic
openai
pydantic
rapidfuzz
tabulate
python-dotenv
```

---

## How to run

```bash
# Run eval against Anthropic model
python eval_harness.py --model claude-opus-4-7 --dataset eval_dataset.json

# Compare two models
python eval_harness.py --model claude-haiku-4-5 --dataset eval_dataset.json
python compare_runs.py runs/claude-opus-4-7 runs/claude-haiku-4-5
```

---

## Expected output

| Script | Expected |
|--------|----------|
| `eval_harness.py` | Per-field accuracy table. Saves `runs/<model>/results.json`. |
| `compare_runs.py` | Side-by-side accuracy table; lists examples where models disagree. |

---

## How to document results

Update `eval_report.md` after each run:
- Model + version + timestamp.
- Per-field accuracy.
- 5 named failure modes with one example each.
- Cost per run.

---

## HireLn relevance

This is the **Quality Bar**. From now on, no HireLn AI feature ships without an eval. Future weeks will:
- Week 7–8: Evaluate retrieval quality.
- Week 9–10: Evaluate agent task success.
- Week 11: Build LLM-as-judge using this same harness.
