# Week 6 — Code

## What lives here

- `instruction_dataset.jsonl` — your HireLn-flavored instruction dataset (100+ examples).
- `train.py` — SFT + LoRA training loop using `trl` + `peft`.
- `inference.py` — load base + adapters, run on a sample input.
- `merge_and_save.py` — (optional) merge LoRA into base for deployment.
- `eval_compare.md` — pre-tune vs post-tune accuracy.
- `adapters/` — saved LoRA weights.
- `loss_curve.png` — training loss.

---

## Setup

For Colab:
- Upload this folder to Colab.
- Pick T4 runtime.

For local:
```bash
cd code
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

`requirements.txt`:
```
torch
transformers
peft
trl
bitsandbytes
accelerate
datasets
matplotlib
pydantic
rapidfuzz
```

---

## How to run

```bash
# Validate dataset
python validate_dataset.py instruction_dataset.jsonl

# Baseline eval (uses your week-5 harness)
python ../../week-05-llm-lifecycle-training-evaluation/code/eval_harness.py \
    --model microsoft/Phi-3-mini-4k-instruct \
    --local

# Fine-tune
python train.py --base microsoft/Phi-3-mini-4k-instruct \
                --dataset instruction_dataset.jsonl \
                --rank 8 --epochs 3

# Run with adapters
python inference.py --base microsoft/Phi-3-mini-4k-instruct --adapters adapters/

# Post-tune eval
# (re-run eval harness pointing to the adapter-loaded model)
```

---

## Expected output

| Script | Expected |
|--------|----------|
| `validate_dataset.py` | All rows pass schema. |
| `train.py` | Loss decreases. Adapters saved. |
| `inference.py` | Generates output that follows your dataset's format. |
| Eval comparison | Shows pre vs post numbers on the same eval set. |

---

## How to document results

In `eval_compare.md`:
- Pre vs post per-field accuracy.
- Cost / latency comparison (rough).
- 3 "wins" (examples where fine-tune fixed the prompt-only failure).
- 3 "losses" (examples where fine-tune introduced new failures).
- Decision: ship or revert.

---

## HireLn relevance

You now have a real artifact for "should we fine-tune for HireLn?". The answer is usually no — but you'll know exactly when yes.
