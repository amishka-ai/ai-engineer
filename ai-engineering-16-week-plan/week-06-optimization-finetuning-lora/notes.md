# Week 6 Notes — Optimization, Fine-tuning & LoRA

## Concept summary

> 5 sentences: how LoRA enables you to fine-tune a 7B model on a single consumer GPU, and why quantization makes inference affordable.

...

---

## My explanation in simple words

### KV cache
...

### Quantization (FP32 → FP16 → INT8 → INT4)
...

### LoRA — what's actually being trained?
- For each weight matrix W (frozen), train two small matrices A (d × r) and B (r × k) such that the new effective weight is W + BA.
- r is small (4 / 8 / 16 / 32). Training A and B is dramatically cheaper than W.

### QLoRA — three tricks
1. Load the base model in 4-bit (NF4 quantization).
2. Train LoRA adapters in higher precision.
3. Paged optimizer for memory.

### Fine-tune vs prompt vs RAG (decision tree)
- Need new **knowledge**? → RAG.
- Need new **behavior / format / style**? → Fine-tune.
- Need quick adjustments? → Prompt.

---

## Diagrams to draw

- [ ] LoRA matrix decomposition (W + BA).
- [ ] KV cache during autoregressive generation.
- [ ] Memory layout for FP16 vs INT4 weights.
- [ ] Decision tree: prompt vs fine-tune vs RAG.

---

## Key terms

| Term | One-line definition |
|------|---------------------|
| KV cache | Cached K and V tensors from past tokens during generation |
| Quantization | Lower-precision weights (and activations) for memory + speed |
| LoRA | Low-rank adapters trained on top of frozen base weights |
| QLoRA | LoRA + 4-bit base model + paged optimizer |
| PEFT | Parameter-Efficient Fine-Tuning (umbrella term) |
| Adapter | Small trainable modules inserted into a frozen model |
| SFT | Supervised fine-tuning (instruction → response pairs) |
| Catastrophic forgetting | Fine-tuned model loses general capabilities |

---

## Confusing points

- [ ] Why does LoRA work so well with such low rank?
- [ ] When does 4-bit quantization break a model?
- [ ] Why is fine-tuning + RAG sometimes better than either alone?

---

## How this applies to HireLn

- Most HireLn features → strong prompts on a frontier model.
- Specialized extractors (high volume, well-defined schema) → consider LoRA on a small model for cost/latency.
- Brand-voice generation (recruiter-facing copy) → fine-tune.
- Knowledge of company-specific job ladders → RAG, not fine-tune.

---

## Interview-style questions

1. Walk me through what LoRA changes during training.
2. When would QLoRA outperform LoRA?
3. What's INT4 doing under the hood?
4. How would you decide: fine-tune vs prompt vs RAG?
5. How do you detect catastrophic forgetting?
6. What's continuous batching?
7. What's speculative decoding?

---

## End-of-week reflection

**What clicked:** ...
**Still fuzzy:** ...
**Score 1–5:** ___
