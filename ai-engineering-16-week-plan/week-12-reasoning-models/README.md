# Week 12 — Reasoning Models

## Learning objective

By end of week, you can: explain what reasoning models are (extended thinking, chain-of-thought, o-series style), benchmark them against non-reasoning models on hiring decisions, and decide when reasoning is worth the cost for HireLn.

---

## Concepts to understand

- Reasoning models (Anthropic extended thinking, OpenAI o-series, DeepSeek R1)
- Chain-of-thought (CoT) prompting (the old way)
- Test-time compute scaling
- When reasoning helps (multi-step, math, planning)
- When reasoning fails (simple lookups, creative writing, latency-sensitive tasks)
- Cost / latency tradeoffs
- Prompt patterns for reasoning models (less prompt, more freedom)

---

## Concept → Resource → Build

| Concept | Resource | Build action |
|---------|----------|--------------|
| Reasoning models overview | AI Engineering Ch. 5; Anthropic + OpenAI docs | Compare 3 model families |
| CoT prompting | AI Engineering Ch. 5 | CoT vs non-CoT on a hiring task |
| Test-time scaling | OpenAI o-series blog; DeepSeek R1 paper (skim) | Sketch the cost curve |
| Reasoning failures | AI Engineering Ch. 5 | Find 3 cases where reasoning hurt |
| Hiring decision prompts | Your week-11 dataset | Build hiring recommendation prompt |
| Model comparison | Your week-11 judge | Run reasoning vs non-reasoning, judge the outputs |

---

## Daily 2-hour schedule

See [`daily-plan.md`](./daily-plan.md).

---

## Weekly deliverable

A **HireLn Hiring Recommendation Engine** prototype:
- Input: candidate profile + JD + interview transcript.
- Output: structured recommendation (`hire` / `no-hire` / `another round`) with reasoning + risk flags.
- Comparison report:
  - Reasoning model (Claude with extended thinking, or o-series).
  - Non-reasoning model (Claude Haiku, GPT-4o-mini).
  - CoT-prompted non-reasoning model (3rd condition).
- Judged by your week-11 LLM-as-judge for quality + bias.

---

## HireLn application

Reasoning models for the **moments that matter most**:
- Final hiring recommendation.
- Trade-off analysis (e.g., "Strong on backend, weak on system design — worth another round?").
- Edge cases where multiple criteria conflict.

For high-volume, low-stakes tasks (parsing, retrieval), keep using fast cheap models.

---

## Definition of done

- [ ] Hiring recommendation prompt + schema.
- [ ] 10 candidate cases run through 3 model conditions.
- [ ] Judge scores all outputs.
- [ ] Cost + latency table per condition.
- [ ] Decision: which model for which HireLn surface.
- [ ] LinkedIn draft.

---

## Common mistakes to avoid

- ❌ Heavy prompt engineering on reasoning models — they prefer minimal scaffolding.
- ❌ Including CoT instructions for o-series — it does CoT internally; conflicting instructions hurt.
- ❌ Ignoring latency. Reasoning takes seconds-to-minutes. Some HireLn surfaces can't tolerate that.
- ❌ Treating reasoning output as fully reliable — it's better, not perfect.
- ❌ Not auditing the reasoning trace for plausibility.

---

## Portfolio artifact this week

- **GitHub-ready artifact:** `recommend.py` producing structured hiring recommendations + `compare_report.md` comparing reasoning model vs CoT vs vanilla on 10 candidate dossiers (judged by your Week 11 judge).
- **LinkedIn post hook:** *"Reasoning model vs CoT vs vanilla — on real hiring decisions. Here's where reasoning earned its 10× cost, and where it didn't."*
- **Demo evidence to capture:** quality/cost/latency table across 3 conditions + one full reasoning trace next to the final structured recommendation + the per-surface decision: "use X for parsing, Y for recommendation."
- **Builds on:** Week 11 (judge scores all conditions).
- **Feeds into:** Week 15 (capstone's recommendation flow uses the chosen reasoning model).

---

## Reflection questions

1. What's the practical difference between CoT and a "true" reasoning model?
2. When does reasoning hurt instead of help?
3. How do you set a cost budget per recommendation?
4. Is the visible thinking trace useful for compliance / auditing?
5. How would you A/B test reasoning vs non-reasoning in HireLn?
6. When does a "smarter" model in fact reduce reliability (overthinking)?
7. Where in HireLn should reasoning models *never* be used?
