# Week 5 — Daily Plan (2 hours/day)

## Day 1 — Lifecycle overview
- **Concept (20):** Watch any short "How ChatGPT was made" video.
- **Reading (35):** AI Engineering Ch. 1.
- **Build (55):** Draft `lifecycle.md` — pretraining → SFT → RLHF/DPO → eval.
- **Reflection (10):** What's still fuzzy?

## Day 2 — SFT + preference tuning
- **Concept (20):** Read HF "Illustrated RLHF" blog.
- **Reading (35):** AI Engineering Ch. 2.
- **Build (55):** Sketch SFT data shape + DPO data shape on paper.
- **Reflection (10):** Where could HireLn collect preference data naturally?

## Day 3 — Eval design
- **Concept (20):** Read AI Engineering Ch. 4 (intro).
- **Reading (35):** AI Engineering Ch. 4 (continued).
- **Build (55):** Decide field schemas for resume + JD eval. Write JSON schemas.
- **Reflection (10):** What edge cases do you want covered?

## Day 4 — Hand-label
- **Concept (20):** Skim "How to write golden datasets" (any blog).
- **Reading (35):** Re-read your own `lifecycle.md` and tighten.
- **Build (55):** Hand-label 30 examples. This is the day's whole build block.
- **Reflection (10):** Note ambiguities — those are your real eval challenges.

## Day 5 — Harness
- **Concept (20):** Skim Anthropic or OpenAI cookbook on structured output.
- **Reading (35):** AI Engineering Ch. 4 (eval automation).
- **Build (55):** `eval_harness.py` — run against one model, output per-field scores.
- **Reflection (10):** What's the cheapest model that's still acceptable?

## Day 6 — Report + comparison
- **Concept (20):** Skim "evaluation pitfalls" (DMLS Ch. 8).
- **Reading (35):** AI Engineering Ch. 4 (continued).
- **Build (55):** Run a second model. Write `eval_report.md`.
- **Reflection (10):** Pick the worst failure and write a 1-paragraph root cause.

## Day 7 — Review & portfolio
- **Concept (20):** Self-test reflection questions.
- **Reading (35):** Skim AI Engineering Ch. 7 (preview week 6).
- **Build (55):** Tag `week-05-done`. Push. Update tracker.
- **Reflection (10):** LinkedIn draft — make eval ROI the angle.
