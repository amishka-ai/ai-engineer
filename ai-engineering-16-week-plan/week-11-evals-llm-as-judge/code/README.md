# Week 11 — Code

## What lives here

- `eval_dataset.jsonl` — 30 interview Q&A triples.
- `rubric.yaml` — 5 criteria + weights + anchors.
- `judge.py` — absolute + pairwise judge with structured output.
- `bias_audit.py` — position + length bias measurement.
- `regression.py` — compare two prompt/model versions.
- `judge_report.md` — sample run + bias numbers.

---

## Setup

```bash
cd code
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

`requirements.txt`:
```
anthropic
openai
pydantic
pyyaml
tabulate
rich
python-dotenv
```

---

## How to run

```bash
# Absolute judging
python judge.py absolute --dataset eval_dataset.jsonl --rubric rubric.yaml

# Pairwise judging (with order-swap)
python judge.py pairwise --dataset eval_dataset.jsonl --rubric rubric.yaml

# Bias audit
python bias_audit.py --dataset eval_dataset.jsonl --rubric rubric.yaml

# Regression: baseline vs new
python regression.py \
    --baseline prompts/v1.txt \
    --new prompts/v2.txt \
    --dataset eval_dataset.jsonl
```

---

## Expected output

| Script | Expected |
|--------|----------|
| `judge.py absolute` | Per-example, per-criterion scores + explanations + weighted total. |
| `judge.py pairwise` | Winner per pair + agreement % across order-swap. |
| `bias_audit.py` | Position bias %, length bias delta. |
| `regression.py` | Per-example win/loss/tie + summary table. |

---

## How to document results

- `judge_report.md`:
  - Example structured output.
  - Bias audit numbers.
  - One regression run with at least one prompt change.
- Keep this report updated whenever you change the rubric.

---

## HireLn relevance

This is the **interview answer scoring engine** + the **regression gate**. Every future HireLn AI feature must pass an eval through this pipeline before shipping.
