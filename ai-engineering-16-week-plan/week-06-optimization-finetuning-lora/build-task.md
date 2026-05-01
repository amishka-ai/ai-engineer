# Week 6 Build Task — LoRA Fine-tune of a Small Model

## Problem statement

Fine-tune a small open-source instruction-tuned model with LoRA on a HireLn-flavored instruction dataset. Compare pre- and post-fine-tune performance using your week-5 eval harness.

---

## Inputs

- 100–300 instruction examples in JSONL format. Choose ONE of:
  - **Resume parsing**: `instruction → JSON output` pairs.
  - **JD rewriting**: `original JD → cleaned JD` pairs.
  - **Interview question style**: `topic → 3 questions in HireLn voice`.
- A small instruction-tuned model. Recommended:
  - `microsoft/Phi-3-mini-4k-instruct` (3.8B, fits free Colab).
  - `Qwen/Qwen2.5-1.5B-Instruct` (1.5B, very cheap).
  - `TinyLlama/TinyLlama-1.1B-Chat-v1.0` (smallest viable).

---

## Outputs

- Trained LoRA adapter weights.
- Loss curve.
- Eval comparison report: pre-tune vs post-tune accuracy on your week-5 eval set.
- A short decision doc: "Will I keep the fine-tuned model or revert to prompting?"

---

## Tech stack suggestion

- `transformers`, `peft`, `trl`, `bitsandbytes`, `accelerate`
- Free Colab GPU (T4) is enough for these models with QLoRA.
- Local CPU works for TinyLlama with QLoRA but is slow.

---

## Step-by-step implementation plan

### Day 1 — Optimization concepts
- Read AI Engineering Ch. 7 (inference + fine-tuning).
- Skim LoRA paper.

### Day 2 — Dataset prep
- Build `instruction_dataset.jsonl`.
- Validate against schema.
- 80/10/10 split: train / val / held-out (held-out = your week-5 eval set).

### Day 3 — Setup + baseline
- Set up Colab / local env.
- Run the *base* model on your eval set; record accuracy.
- This is the "before" number.

### Day 4 — LoRA fine-tune
- Use `trl.SFTTrainer` with LoRA config (r=8 or 16).
- Train for 1–3 epochs.
- Save adapters.
- Plot loss.

### Day 5 — Evaluate
- Load base + adapters.
- Re-run week-5 eval harness.
- Save the "after" number.

### Day 6 — Compare + decide
- `eval_compare.md`:
  - Per-field accuracy: before vs after.
  - Cost per request before vs after (rough).
  - Latency before vs after (rough).
  - Decision: keep fine-tune or revert?

### Day 7 — Reflect & ship
- Tag `week-06-done`. Update tracker. LinkedIn post — focus on the **decision**, not the tech.

---

## Acceptance criteria

- [ ] Dataset valid (passes schema check on every row).
- [ ] Fine-tune runs to completion; loss visibly decreases.
- [ ] Adapter weights saved + loadable.
- [ ] Pre/post eval comparison committed.
- [ ] Decision doc with reasoning.

---

## Stretch goals

- Try two different LoRA ranks (r=4 vs r=16) and compare.
- Try different `alpha`/`dropout` configs.
- Try DPO on a small preference dataset (HF `trl.DPOTrainer`) — preview real preference tuning.
- Quantize the merged model to GGUF and test on `llama.cpp`.

---

## How to make it portfolio-ready

- Show the decision clearly: "I fine-tuned. It improved field-X by Y%. I would/wouldn't ship it because..."
- Include both the dataset and a sample of model outputs (3 good, 2 bad).
- Discuss costs: tokens/sec before/after, dollars per 1k requests.
- HireLn relevance: when (and **only when**) it's worth fine-tuning.
