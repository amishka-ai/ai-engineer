# Week 11 Notes — Evals & LLM-as-Judge

## Concept summary

> 5 sentences: when LLM-as-judge is reliable, when it isn't, and what guardrails you need.

...

---

## My explanation in simple words

### Pairwise vs absolute scoring
- Pairwise: "is A better than B?" — robust, calibrated, but expensive.
- Absolute: "score A from 1–5" — cheap, can drift, position-stable.

### Rubric design
- 3–6 criteria.
- Each criterion: name, weight, anchor descriptions ("1: missing", "5: complete").
- Output: score per criterion + explanation, then weighted sum.

### Bias modes
| Bias | What it is | Mitigation |
|------|------------|------------|
| Position | A tends to win regardless of content | Swap order, average |
| Length | Longer answers favored | Anchor scoring on rubric only |
| Self-preference | Judge favors its own model's outputs | Use different judge model |
| Politeness | Friendly tone wins over correctness | Rubric heavily weighted on accuracy |

### Faithfulness vs answer relevance
- Faithfulness: does the answer follow from the retrieved context?
- Answer relevance: does the answer address the question?
- Both must pass.

---

## Diagrams to draw

- [ ] Eval pipeline: dataset → model → judge → report.
- [ ] Pairwise judge with order-swap.
- [ ] Rubric scoring example.
- [ ] Regression flow on prompt change.

---

## Key terms

| Term | One-line definition |
|------|---------------------|
| Rubric | Structured criteria for scoring |
| Anchor | Concrete description tied to a score level |
| Pairwise | A vs B comparison |
| Absolute | Single sample on a scale |
| Position bias | Judge prefers A or B regardless of quality |
| Length bias | Judge prefers longer outputs |
| Self-preference | Judge prefers its own model's style |
| Golden dataset | Curated, human-verified examples |
| Regression eval | Compare new vs baseline on the same set |

---

## Confusing points

- [ ] How many examples is enough?
- [ ] When should I trust the judge as production gate?
- [ ] How to evaluate the judge itself?

---

## How this applies to HireLn

- Interview answer scoring at scale.
- Automatic feedback for recruiters / hiring managers.
- Regression gate: any prompt or model change must pass eval.
- Audit trail: judge explanations in candidate reports for transparency.

---

## Interview-style questions

1. Walk me through one pairwise judge step with order-swap.
2. How do you detect position bias?
3. Why is rubric scoring usually better than holistic?
4. When does LLM-as-judge fail?
5. How do you keep golden datasets fresh?
6. What's the cost-tradeoff between human and LLM evaluation?

---

## End-of-week reflection

**What clicked:** ...
**Still fuzzy:** ...
**Score 1–5:** ___
