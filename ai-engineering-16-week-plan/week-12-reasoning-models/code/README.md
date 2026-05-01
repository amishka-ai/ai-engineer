# Week 12 — Code

## What lives here

- `dossiers/` — 10 synthetic candidate dossiers (JSON).
- `schemas.py` — Pydantic recommendation schema.
- `recommend.py` — runs a recommendation prompt against a model.
- `run_compare.py` — runs all 10 dossiers through 3 conditions; saves outputs.
- `judge_compare.py` — uses week-11 judge to score each condition.
- `compare_report.md` — final quality / cost / latency table + decision.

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
tabulate
rich
python-dotenv
```

---

## How to run

```bash
# Single case demo
python recommend.py --dossier dossiers/case_01.json --model claude-opus-4-7 --thinking on

# Run all conditions
python run_compare.py --dossiers dossiers/ --out runs/

# Judge + comparison
python judge_compare.py --runs runs/ --rubric ../../week-11-evals-llm-as-judge/code/rubric.yaml
```

---

## Expected output

| Script | Expected |
|--------|----------|
| `recommend.py` | Structured recommendation with strengths, risks, evidence quotes, confidence. |
| `run_compare.py` | One folder per condition with all 10 outputs + token/latency logs. |
| `judge_compare.py` | Per-condition quality score + cost + latency table; written to `compare_report.md`. |

---

## How to document results

- `compare_report.md`:
  - Quality / cost / latency table.
  - One full reasoning trace example.
  - Decision: model X for surface A, model Y for surface B.
- One paragraph per condition's strengths/weaknesses.

---

## HireLn relevance

This is **HireLn's hiring recommendation engine**. Reasoning is reserved for the high-stakes moments. Cheap models still drive the high-volume work.
