# Week 5 Notes — LLM Lifecycle, Training & Evaluation

## Concept summary

> 5 sentences: how a modern LLM goes from "pile of internet text" to "ChatGPT-quality assistant".

...

---

## My explanation in simple words

### Pretraining (one paragraph)
...

### SFT (one paragraph)
...

### RLHF and DPO (one paragraph each)
...

### Evaluation: what makes a good eval?
- Disjoint from training/SFT data.
- Reflects production traffic distribution.
- Has clear right/wrong answers (or graded rubrics).
- Stable over time so you can compare across model versions.
- Cheap enough to run frequently.

---

## Diagrams to draw

- [ ] Full lifecycle: pretraining → SFT → preference tuning → eval → production.
- [ ] RLHF reward model + PPO loop.
- [ ] DPO simplified flow.
- [ ] Eval pipeline: dataset → model → score → report.

---

## Key terms

| Term | One-line definition |
|------|---------------------|
| Pretraining | Self-supervised next-token prediction on massive corpora |
| SFT | Supervised fine-tuning on instruction-response pairs |
| Preference data | Pairs of (chosen, rejected) responses to the same prompt |
| RLHF | Reinforcement Learning from Human Feedback (reward model + PPO) |
| DPO | Direct Preference Optimization — RLHF without an explicit reward model |
| ORPO | Odds Ratio Preference Optimization — combined SFT + preference |
| Golden dataset | Curated, human-verified eval set |
| Faithfulness | Does the answer reflect the source content? |
| Groundedness | Is the claim supported by retrieved evidence? |
| LLM-as-judge | Use an LLM to grade other LLMs against a rubric |

---

## Confusing points

- [ ] DPO — does it really skip the reward model?
- [ ] Why is helpfulness/harmlessness *trained* and not just prompted?
- [ ] Why is benchmarks-on-the-internet-eval (MMLU etc.) a poor predictor of HireLn-specific quality?

---

## How this applies to HireLn

- HireLn doesn't pretrain. Probably doesn't even SFT a base model. It buys a strong model and tunes prompts + retrieves data.
- HireLn **definitely needs** evals — every customer-facing AI output must pass an eval gate.
- Preference data could come from recruiters tagging "good summary" vs "bad summary" — that's HireLn's RLHF moat.

---

## Interview-style questions

1. Walk me through training a chat model from a base model.
2. RLHF vs DPO — pros, cons, when to pick.
3. How do you design an eval that doesn't go stale?
4. What makes a eval more valuable than a benchmark?
5. When would you use field-level exact match vs LLM-as-judge?
6. How do you avoid "evaluation gaming" — model good at the eval, bad in production?
7. What's faithfulness vs groundedness?

---

## End-of-week reflection

**What clicked:** ...
**Still fuzzy:** ...
**Score 1–5:** ___
