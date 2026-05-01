# Week 4 — Code

## What lives here

- `mini_gpt.py` — decoder-only transformer (embedding + N blocks with causal mask + LM head).
- `train.py` — training script with batching, loss, optimizer, checkpointing.
- `generate.py` — sampling with greedy / temperature / top-k / top-p.
- `corpus/` — small text corpus (Tiny Shakespeare or JDs).
- `checkpoints/mini_gpt.pt` — trained weights.
- `loss_curve.png` — training loss curve.
- `samples.txt` — 5 generations per sampling strategy.

---

## Setup

```bash
cd code
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

`requirements.txt`:
```
torch
tiktoken
matplotlib
tqdm
```

---

## How to run

```bash
# Train
python train.py --corpus corpus/tiny_shakespeare.txt --steps 5000 --ctx 256

# Generate (greedy)
python generate.py --ckpt checkpoints/mini_gpt.pt --prompt "First Citizen:" --strategy greedy

# Generate (top-p sampling)
python generate.py --ckpt checkpoints/mini_gpt.pt --prompt "ROMEO:" --strategy top_p --top_p 0.9 --temperature 0.8
```

---

## Expected output

| Script | Expected |
|--------|----------|
| `train.py` | Loss decreases over steps; final val loss around 1.5–2.5 on Tiny Shakespeare. `loss_curve.png` written. |
| `generate.py` | Coherent (or stylistically right) samples after enough training. Different strategies produce different outputs. |

---

## How to document results

- Embed `loss_curve.png` in this README.
- Paste an early sample (10% of training) and a final sample side-by-side — the contrast is the win.
- Note model config: layers, heads, dim, params, training time.

---

## HireLn relevance

- Generation is foundational for: interview question generation, summary writing, recruiter notes.
- Now that you've seen sampling strategies, you can reason about choosing temperature for HireLn copy:
  - Compliance-relevant text → greedy.
  - Recruiter brainstorming → top-p around 0.9.
- This model is too tiny for production, but the wiring is identical to the API-based models you'll use from week 7 onward.
