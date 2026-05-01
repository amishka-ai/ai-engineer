# Week 5 — LLM Lifecycle, Training & Evaluation

## Learning objective

By end of week, you can: describe the full lifecycle of a modern LLM (pretraining → SFT → preference tuning → eval), build a small evaluation dataset for a HireLn task, and run repeatable evals against an API model.

---

## Concepts to understand

- Pretraining vs post-training
- Supervised fine-tuning (SFT)
- RLHF, DPO, ORPO (high-level)
- Preference data
- Evaluation: accuracy, faithfulness, helpfulness, groundedness
- Evaluation datasets — how good ones are designed
- Held-out vs golden vs production traffic

---

## Concept → Resource → Build

| Concept | Resource | Build action |
|---------|----------|--------------|
| Pretraining | AI Engineering Ch. 1; Raschka Ch. 6 | Read + write summary |
| SFT | AI Engineering Ch. 2 | Sketch SFT data shape for HireLn |
| RLHF / DPO | AI Engineering Ch. 2; HF blog "Illustrated RLHF" | Diagram RLHF flow |
| Eval datasets | AI Engineering Ch. 4 | Build a 30-example HireLn eval dataset |
| LLM-as-judge (preview) | AI Engineering Ch. 4 | Sketch a judge rubric |
| Eval harness | `lm-eval` / `promptfoo` / hand-rolled | Write a tiny eval harness in python |

---

## Daily 2-hour schedule

See [`daily-plan.md`](./daily-plan.md).

---

## Weekly deliverable

- `eval_dataset.json` — 30 labeled examples for **resume parsing** + **JD field extraction**.
- `eval_harness.py` — runs an API model against the dataset, computes per-field accuracy.
- `eval_report.md` — results table + failure mode analysis.
- A short doc: `lifecycle.md` summarizing pretraining → SFT → preference tuning → eval in your own words.

---

## HireLn application

This is **HireLn Quality Bar v1**. Going forward, every HireLn AI feature should pass an eval before shipping. The dataset you build this week becomes the gate.

- Tasks evaluated:
  - Resume parsing: extract name, role, years experience, top 3 skills, education.
  - JD field extraction: title, must-have skills, nice-to-have, seniority.

---

## Definition of done

- [ ] `eval_dataset.json` has 30 examples with ground-truth fields.
- [ ] `eval_harness.py` runs end-to-end and prints per-field accuracy.
- [ ] You can explain pretraining → SFT → preference tuning in 3 paragraphs.
- [ ] `eval_report.md` includes 5 documented failure modes.
- [ ] LinkedIn draft.

---

## Common mistakes to avoid

- ❌ Eval set with only happy-path examples. Add edge cases (missing fields, weird formats).
- ❌ Treating BLEU/ROUGE as a meaningful eval for structured extraction. Use field-level exact-match + fuzzy-match.
- ❌ Conflating SFT data with eval data. They must be disjoint.
- ❌ Building one giant eval. Smaller, sharper evals beat one giant one.
- ❌ No human review of the eval dataset itself — your ground truth must be right.

---

## Portfolio artifact this week

- **GitHub-ready artifact:** `eval_dataset.json` (30 hand-labeled examples), `eval_harness.py` (model-agnostic, prompt-cache-aware), and `eval_report.md` comparing two model variants on the same set.
- **LinkedIn post hook:** *"Most AI features ship without evals. Here's the smallest one I'd insist on for any HireLn parser — including the 5 failure modes I found in the first run."*
- **Demo evidence to capture:** per-field accuracy table for both models + 5 named failure modes with one example each + cost/run delta.
- **Builds on:** Weeks 1–4 (you now know what models are doing under the hood).
- **Feeds into:** Weeks 6, 8, 11, 15 — this harness is the **gate** every future feature must pass.

---

## Reflection questions

1. Why is pretraining alone insufficient for chat models?
2. What's the real difference between SFT and RLHF — what does each fix?
3. DPO vs RLHF — when would you pick which?
4. How would you build an eval for "resume parsing" that actually predicts production quality?
5. What's the difference between an eval dataset and a benchmark?
6. When does LLM-as-judge fail? (Preview week 11.)
7. How do you keep an eval set fresh in production?
