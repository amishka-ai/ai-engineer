# Week 4 Notes — Causal Transformer & Mini-GPT

## Concept summary

> 5 sentences: how a decoder-only transformer is trained and how it generates.

...

---

## My explanation in simple words

### Causal masking
...

### Autoregressive generation (greedy → sampling)
...

### Training loop (one full step)
...

### Sampling strategies
| Strategy | What it does | When to use |
|----------|--------------|-------------|
| Greedy | Pick argmax | Deterministic, repetitive |
| Temperature | Reshape distribution | Controls randomness |
| Top-k | Sample from top-k tokens | Diversity with safety |
| Top-p | Sample from smallest set with cumulative prob ≥ p | Adaptive top-k |

---

## Diagrams to draw

- [ ] Causal mask matrix (lower triangular).
- [ ] Training: input shifted vs target shifted.
- [ ] Generation loop: token → model → next token.
- [ ] Logit → temperature → softmax → sample.

---

## Key terms

| Term | One-line definition |
|------|---------------------|
| Causal mask | Upper-triangular `-inf` mask preventing attention to future |
| Autoregressive | Generates one token at a time, conditioned on previous |
| Teacher forcing | Train on ground-truth previous tokens, not model's own outputs |
| Logits | Pre-softmax scores per vocab token |
| Temperature | Scalar dividing logits before softmax |
| Top-k | Keep k highest-prob tokens, renormalize |
| Top-p (nucleus) | Keep smallest set summing to ≥ p, renormalize |
| LM head | Linear projection to vocab size |
| Tied weights | Input embedding and LM head share weights |

---

## Confusing points

- [ ] Why shift-by-one for targets?
- [ ] Why does the model still learn even when most attention is masked out?
- [ ] What does "context length" actually constrain?

---

## How this applies to HireLn

- Interview question generation, candidate report writing, summary generation = autoregressive.
- Sampling strategy choice affects recruiter-facing quality:
  - Recruiter summaries: low temperature (deterministic, factual).
  - Question generation: medium temperature (varied but on-topic).
  - Avoid: high temperature on anything compliance-relevant.

---

## Interview-style questions

1. Why is causal masking necessary?
2. Walk me through one training step of a GPT.
3. Why do we use cross-entropy as the loss?
4. What's KV caching and why does it speed up generation? (Preview week 6.)
5. When would top-p outperform top-k?
6. How does context length affect compute and memory?
7. Decoder-only vs encoder-decoder — when do you pick which?

---

## End-of-week reflection

**What clicked:** ...
**Still fuzzy:** ...
**Score 1–5:** ___
