# Week 6 — Optimization, Fine-tuning & LoRA

## Learning objective

By end of week, you can: explain the inference-time and training-time optimizations that make modern LLMs deployable, fine-tune a small open model with LoRA on an instruction dataset, and reason about when fine-tuning is the right move for HireLn vs prompt engineering vs RAG.

---

## Concepts to understand

- KV cache (the why and the cost)
- Inference optimizations: continuous batching, speculative decoding (high level)
- Quantization (FP32 → FP16 → INT8 → INT4); GPTQ / AWQ / GGUF
- LoRA + QLoRA — what's actually being trained
- PEFT (parameter-efficient fine-tuning) ecosystem
- Dataset preparation for SFT
- Evaluation of fine-tuned models (re-use Week 5 harness)
- When to fine-tune vs prompt vs retrieve

---

## Concept → Resource → Build

| Concept | Resource | Build action |
|---------|----------|--------------|
| KV cache | Raschka Ch. 7; AI Engineering Ch. 7 | Add naive KV cache to your week-4 mini-GPT (optional but gold) |
| Quantization | AI Engineering Ch. 7; HF `bitsandbytes` docs | Load a model in 4-bit and measure memory |
| LoRA | Raschka Ch. 7; LoRA paper | Sketch which matrices LoRA modifies |
| QLoRA | QLoRA paper (skim) | Note the 3 tricks (4-bit base, LoRA, paged optimizer) |
| Dataset prep | HF SFT trainer docs | Build a 100–300 example instruction dataset for HireLn |
| Fine-tune small model | HF `peft` + `trl` | Run a real LoRA fine-tune (or fully simulate with a tiny model on CPU/colab) |
| Evaluate fine-tuned model | Week 5 harness | Re-run eval to measure improvement |

---

## Daily 2-hour schedule

See [`daily-plan.md`](./daily-plan.md).

---

## Weekly deliverable

- `instruction_dataset.jsonl` — 100–300 examples for **HireLn-flavored extraction or rewriting**.
- A LoRA fine-tune of a small open model (e.g., `phi-3-mini`, `qwen2.5-1.5b`, `tinyllama`) on a free Colab GPU (or QLoRA on CPU if absolutely needed).
- `eval_compare.md` — pre-finetune vs post-finetune scores using your week-5 harness.
- A note: **when fine-tuning is worth it for HireLn vs prompt vs RAG**.

---

## HireLn application

Two HireLn-flavored use cases to pick from:

1. **Custom resume field extractor** — fine-tune a small model to output HireLn's exact JSON schema reliably. Beats prompt engineering on cost + latency.
2. **Interview-question style tuner** — fine-tune to write questions in HireLn's brand voice.

Pick one. Do not do both.

---

## Definition of done

- [ ] You can explain LoRA in 3 sentences without notes.
- [ ] Instruction dataset has 100+ examples, valid JSONL.
- [ ] Fine-tune ran (loss decreased).
- [ ] Eval comparison committed: pre-finetune vs post-finetune.
- [ ] One paragraph: "would I actually fine-tune for HireLn or just keep prompting?"
- [ ] LinkedIn draft.

---

## Common mistakes to avoid

- ❌ Fine-tuning a base (non-instruction) model with chat-style data — start from an instruction-tuned base.
- ❌ Tiny dataset, huge LoRA rank — overfits in seconds.
- ❌ No eval — you'll claim victory without proof.
- ❌ Fine-tuning when prompt engineering would have worked. Always try a strong prompt first.
- ❌ Confusing SFT data with RAG data. SFT teaches behavior; RAG provides knowledge.

---

## Portfolio artifact this week

- **GitHub-ready artifact:** LoRA adapter weights for a small instruction-tuned model + `eval_compare.md` showing pre-tune vs post-tune accuracy on the Week 5 eval set + a clear ship-or-revert decision doc.
- **LinkedIn post hook:** *"LoRA fine-tuned a small model on a free Colab T4. The bigger story is what happened to the eval — and why I'd/wouldn't ship it."*
- **Demo evidence to capture:** before/after per-field accuracy table + cost-per-1k-requests delta + 3 example outputs per condition.
- **Builds on:** Week 5 eval harness (the only credible way to claim improvement).
- **Feeds into:** Calibrated judgement on **fine-tune vs prompt vs RAG** for every future HireLn feature.

---

## Reflection questions

1. What does LoRA actually update? Where does the rank-r matter?
2. When is QLoRA preferable to LoRA?
3. Why does KV caching dramatically speed up inference?
4. What's the precision/quality tradeoff at FP16 vs INT8 vs INT4?
5. When would you choose to fine-tune over prompt engineering for HireLn?
6. How would you detect that fine-tuning has hurt generalization?
7. How does fine-tuning interact with RAG?
