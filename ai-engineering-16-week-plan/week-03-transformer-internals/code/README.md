# Week 3 — Code

## What lives here

- `attention.py` — `scaled_dot_product_attention(Q, K, V, mask=None)` function.
- `multi_head_attention.py` — `class MultiHeadAttention(nn.Module)`.
- `layernorm.py` — hand-rolled LayerNorm matching `nn.LayerNorm`.
- `ffn.py` — `class FFN(nn.Module)` (Linear → GELU → Linear).
- `transformer_block.py` — full pre-norm transformer block.
- `forward_pass_demo.py` — runs a `[2, 8, 64]` tensor through the block, prints shapes.
- `tests/` — `pytest` suite with shape + equivalence checks.
- `attention_heatmap.png` — attention weights visualized on a sample sentence.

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
einops
matplotlib
pytest
```

---

## How to run

```bash
# Forward pass demo
python forward_pass_demo.py

# Run tests
pytest -v

# Visualize attention on a sample
python visualize_attention.py --text "Senior Python engineer with FastAPI experience"
```

---

## Expected output

| Script | Expected |
|--------|----------|
| `forward_pass_demo.py` | Prints input shape, attention output shape, FFN output shape, block output shape — all `[2, 8, 64]`. |
| `pytest` | All tests pass: shape checks, MHA equivalence to `torch.nn.MultiheadAttention`, LayerNorm equivalence to `nn.LayerNorm`. |
| `visualize_attention.py` | Saves `attention_heatmap.png` showing per-head attention weights. |

---

## How to document results

In this README under `Run log`:
- Paste pytest output.
- Embed `attention_heatmap.png`.
- Add a paragraph: "What surprised me about attention weights" and "Why each component is in the block".

---

## HireLn relevance

You're not building a HireLn feature this week — you're earning the right to debug the next 13 weeks. When week 7's RAG retrieves the wrong chunk, you'll know whether attention is the suspect or not.
