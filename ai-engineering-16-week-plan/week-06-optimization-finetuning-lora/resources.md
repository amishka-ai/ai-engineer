# Week 6 — Resources

## Primary reading
- **AI Engineering — Huyen Ch. 7** (inference + fine-tuning).
- **Build a LLM From Scratch — Raschka Ch. 7** (instruction fine-tuning).
- **LoRA paper** (Hu et al., 2021) — read intro + algorithm.
- **QLoRA paper** (Dettmers et al., 2023) — read intro.

## Secondary reading
- **HF `peft` library docs** (`huggingface.co/docs/peft`).
- **HF `trl` library docs** (`huggingface.co/docs/trl`) — `SFTTrainer`, `DPOTrainer`.
- **`bitsandbytes` README** for 4-bit / 8-bit loading.

## Optional
- **vLLM blog posts** (continuous batching, paged attention).
- **Speculative decoding paper** (Leviathan et al.) — skim.
- **GPTQ / AWQ quantization** quick blogs.

## Code references
- HF SFT Trainer + LoRA quickstart Colab.
- `peft.LoraConfig` source.
- `accelerate` config for single-GPU training.

## Search terms
- "LoRA fine-tune phi-3"
- "QLoRA Colab T4"
- "PEFT LoRA target_modules"
- "fine-tune vs prompt engineering"
- "catastrophic forgetting fine-tune"
- "merge LoRA weights"
- "quantization NF4 vs FP4"
