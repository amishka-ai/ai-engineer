# Week 11 — Evals & LLM-as-Judge

## Learning objective

By end of week, you can: design a rubric-based LLM-as-judge for free-text outputs, build a regression eval pipeline you can run on every prompt change, and articulate when LLM judges fail and how to detect it.

---

## Concepts to understand

- LLM-as-judge: pairwise vs absolute scoring
- Rubric design (criteria, weights, anchors)
- Golden datasets + augmentation strategies
- Hallucination evaluation
- Faithfulness vs answer relevance
- Human evaluation (when, how, cost)
- Regression testing for prompts and models
- Bias and noise in LLM judges (position bias, length bias, self-preference)

---

## Concept → Resource → Build

| Concept | Resource | Build action |
|---------|----------|--------------|
| LLM-as-judge basics | AI Engineering Ch. 4; "LLM-as-a-Judge" papers | Build minimal pairwise judge |
| Rubric design | AI Engineering Ch. 4 | Write rubric for "good interview answer" |
| Golden datasets | DMLS Ch. 8 | Build 30 golden interview answers |
| Hallucination | AI Engineering Ch. 4 | Add a faithfulness check |
| Bias detection | AI Engineering Ch. 4 | Test position bias on your judge |
| Regression eval | AI Engineering Ch. 4 | Plug judge into a CI-like flow |

---

## Daily 2-hour schedule

See [`daily-plan.md`](./daily-plan.md).

---

## Weekly deliverable

A **HireLn Interview Answer Judge**:
- 30-question evaluation set (interview Q + good A + bad A).
- Rubric with 5 criteria (relevance, technical correctness, clarity, completeness, communication).
- LLM-judge that scores answers and produces explanations.
- Regression report: pass/fail on changes.
- Bias audit: position bias, length bias.

---

## HireLn application

This is **HireLn's interview answer scorer**. Recruiters get an automatic, rubric-based score with explanations for any candidate answer. Eventually used for both async screening and interview reports.

---

## Definition of done

- [ ] 30 graded interview Q&A pairs.
- [ ] Judge produces scores + explanations for each rubric criterion.
- [ ] Position bias measured (swap A/B; how often does judge flip?).
- [ ] Length bias measured (longer answers favored?).
- [ ] Regression eval that compares two prompt versions.
- [ ] LinkedIn draft.

---

## Common mistakes to avoid

- ❌ One holistic score — always break into rubric criteria.
- ❌ Pairwise judge without flipping order — gives biased results.
- ❌ Using a weaker model to judge a stronger model.
- ❌ Mixing eval data with training/few-shot examples.
- ❌ Trusting the judge without spot-checking with humans.

---

## Portfolio artifact this week

- **GitHub-ready artifact:** `judge.py` (absolute + pairwise w/ order swap) + `bias_audit.py` (position + length bias numbers) + `regression.py` comparing two prompt versions + `judge_report.md`.
- **LinkedIn post hook:** *"I caught my own LLM judge with a 30% position bias on hiring evaluations. Here's how I measured it — and the fix."*
- **Demo evidence to capture:** one full structured judge output (per-criterion scores + explanations) + bias-audit numbers table + a regression run showing one prompt change winning/losing examples.
- **Builds on:** Week 5 eval harness.
- **Feeds into:** Week 12 (judge gates the recommendation engine), Week 15 (capstone eval gate).

---

## Reflection questions

1. When does pairwise beat absolute scoring?
2. How do you correct for position bias?
3. What's the difference between faithfulness and answer relevance?
4. When should a human check the judge?
5. How would you keep evals fresh in production?
6. What kinds of HireLn outputs are unsuitable for LLM judges?
7. What's the right cadence to re-run regression evals?
