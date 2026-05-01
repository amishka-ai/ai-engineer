# Week 11 Build Task — HireLn Interview Answer Judge

## Problem statement

Build an LLM-as-judge that scores candidate interview answers against a rubric, and a regression eval pipeline that runs on every prompt/model change.

---

## Inputs

- 30 interview Q&A triples: `(question, good_answer, bad_answer)` across roles (backend, frontend, data, PM).
- A rubric with 5 criteria + weights.

---

## Outputs

- `judge.py` — pairwise + absolute scoring with rubric.
- `regression.py` — eval new prompt/model vs baseline.
- `bias_audit.py` — position bias + length bias measurements.
- `eval_dataset.jsonl` — 30 examples.
- `judge_report.md` — sample run + bias numbers.

---

## Tech stack suggestion

- `anthropic` SDK (or OpenAI).
- `pydantic` for structured judge output.
- `tabulate` / `rich` for reports.

---

## Step-by-step implementation plan

### Day 1 — Build dataset
- 30 Q&A triples across 4 roles. Hand-craft good/bad answers.
- Save as `eval_dataset.jsonl`.

### Day 2 — Rubric design
- 5 criteria: relevance, technical correctness, clarity, completeness, communication.
- Weights summing to 1.
- Each criterion: 1–5 anchors with descriptions.

### Day 3 — Absolute judge
- `judge.py absolute` — input: Q + A → output: per-criterion scores + explanations + weighted sum.
- Test on 10 examples.

### Day 4 — Pairwise judge + order swap
- `judge.py pairwise` — input: Q + A + B → output: winner + reasoning.
- Always run twice (A,B) and (B,A); record agreement.

### Day 5 — Bias audit
- Position bias: % of cases where order-swap flips winner.
- Length bias: append filler to "good" or "bad" and check if scoring shifts.
- Save numbers.

### Day 6 — Regression
- `regression.py`: take a baseline prompt + new prompt, run both on dataset, compare.
- Output: which examples regressed, win/loss/tie.

### Day 7 — Reflect & ship
- Tag `week-11-done`. Update tracker. LinkedIn post.

---

## Acceptance criteria

- [ ] 30 dataset examples committed.
- [ ] Absolute judge produces structured output (Pydantic-validated).
- [ ] Pairwise judge swaps order; agreement % reported.
- [ ] Position + length bias measured numerically.
- [ ] Regression report works end-to-end.

---

## Stretch goals

- Add human-in-the-loop spot-checking (sample 5 → human reviews).
- Try 2 different judge models; measure inter-judge agreement.
- Add `ragas`-style faithfulness for RAG-grounded answers.
- Export per-criterion explanations to a candidate-facing report mockup.

---

## How to make it portfolio-ready

- Bias audit numbers in the README.
- One example judge output (full structured) shown.
- Discussion of "when not to use LLM-as-judge".
- HireLn relevance: this is the **interview scoring engine**.
