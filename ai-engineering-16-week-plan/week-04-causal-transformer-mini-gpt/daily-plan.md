# Week 4 — Daily Plan (2 hours/day)

## Day 1 — Causal masking
- **Concept (20):** Watch first 30 min of Karpathy "Let's build GPT".
- **Reading (35):** Raschka Ch. 4 (causal masking section).
- **Build (55):** Add `causal_mask=True` to your week-3 attention. Test.
- **Reflection (10):** What does the mask matrix look like? Sketch.

## Day 2 — Mini-GPT architecture
- **Concept (20):** Skim Karpathy nanoGPT model definition.
- **Reading (35):** Raschka Ch. 5 — model class.
- **Build (55):** `mini_gpt.py` — embedding + N blocks + final LN + LM head.
- **Reflection (10):** Verify shapes from input → logits.

## Day 3 — Training loop
- **Concept (20):** Watch Karpathy training-loop section.
- **Reading (35):** Raschka Ch. 5 — training section.
- **Build (55):** `train.py` — batching, loss, optimizer, log loss.
- **Reflection (10):** Does loss decrease in 100 steps? If not, debug.

## Day 4 — Train fully
- **Concept (20):** Skim "loss curves and what they mean".
- **Reading (35):** Raschka Ch. 5 — checkpointing.
- **Build (55):** Train to convergence on small corpus. Save checkpoint + loss curve.
- **Reflection (10):** Train vs val gap — overfitting?

## Day 5 — Sampling
- **Concept (20):** Hands-On Ch. 4 (sampling strategies).
- **Reading (35):** Raschka Ch. 5 — generation section.
- **Build (55):** `generate.py` with greedy / temperature / top-k / top-p. 5 samples each.
- **Reflection (10):** Pick one favorite, one disaster sample.

## Day 6 — HireLn touch + polish
- **Concept (20):** Read Hands-On Ch. 4 prompt sections.
- **Reading (35):** AI Engineering Ch. 5 (preview week 12 — generation/decoding).
- **Build (55):** (Optional) train second model on JD corpus. Polish docs.
- **Reflection (10):** What would you need to fix to make this useful for HireLn?

## Day 7 — Review & portfolio
- **Concept (20):** Self-test reflection questions.
- **Reading (35):** Skim AI Engineering Ch. 1 (re-read).
- **Build (55):** Tag `week-04-done`, push, update tracker.
- **Reflection (10):** LinkedIn post — include sample generations.
