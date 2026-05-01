# Week 5 Build Task — Eval Dataset + Eval Harness for Resume/JD Extraction

## Problem statement

Build a small but rigorous evaluation pipeline for two HireLn AI tasks:

1. **Resume parsing**: extract `name`, `current_role`, `years_experience`, `top_skills` (list), `education`.
2. **JD extraction**: extract `title`, `must_have_skills` (list), `nice_to_have_skills` (list), `seniority_level`.

Run a real LLM (Claude / GPT-4o / open-source via Ollama) against your dataset and produce a per-field accuracy report.

---

## Inputs

- 30 examples total: 15 resumes, 15 JDs.
- Each with hand-labeled ground truth in JSON.
- Mix: easy cases, weird formats, missing fields, bilingual snippets.

---

## Outputs

- `eval_dataset.json` — labeled.
- `eval_harness.py` — runs prompts against an API, scores per-field.
- `eval_report.md` — per-field accuracy, top failures, root causes.

---

## Tech stack suggestion

- Python 3.11+
- `anthropic` or `openai` SDK (use prompt caching where supported).
- `pydantic` for structured output schemas.
- `rapidfuzz` for fuzzy match on string fields.
- `tabulate` or `rich` for report formatting.

---

## Step-by-step implementation plan

### Day 1 — Lifecycle reading
- AI Engineering Ch. 1–2.
- Write `lifecycle.md` summary.

### Day 2 — Dataset design
- Decide field schemas. Write JSON schemas.
- Pick or generate 15 resumes + 15 JDs.

### Day 3 — Hand-label
- Label all 30. Treat your ground truth like a contract.
- Have at least 5 "edge cases" (missing fields, ambiguous, foreign language).

### Day 4 — Harness
- `eval_harness.py`:
  - Load dataset.
  - For each example: prompt LLM to return JSON matching schema.
  - Parse + score per field (exact match for enums, fuzzy match for strings, set overlap for lists).

### Day 5 — Run + analyze
- Run against one model. Compute per-field accuracy.
- Run against a second model (or same model with different prompt).
- Save outputs in `runs/`.

### Day 6 — Report
- `eval_report.md`:
  - Per-field accuracy table.
  - Confusion table for `seniority_level`.
  - 5 documented failure modes with examples + hypothesized causes.

### Day 7 — Reflect & ship
- Tag `week-05-done`. Update tracker. LinkedIn post.

---

## Acceptance criteria

- [ ] `eval_dataset.json` valid against schema, 30 examples.
- [ ] `eval_harness.py` produces reproducible results (fixed seed, fixed model version).
- [ ] Per-field accuracy table produced.
- [ ] 5 named failure modes in `eval_report.md`.
- [ ] At least 2 model variants compared.

---

## Stretch goals

- Add a confidence score per field (LLM self-eval) and check calibration.
- Compute disagreement between two models on the same example as a proxy for difficulty.
- Add an LLM-as-judge for free-text fields (preview week 11).
- Wire the harness into a GitHub Action so any prompt change re-runs evals.

---

## How to make it portfolio-ready

- Pin model versions in the report — the eval is only meaningful with a frozen model.
- Include the dataset (synthetic only) in the repo.
- Show two model comparisons side-by-side.
- Note: this is the **HireLn Quality Bar** that gates every future feature.
