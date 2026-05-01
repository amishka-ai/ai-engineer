# Week 3 Build Task — Transformer Block From Scratch

## Problem statement

Implement, by hand in PyTorch, a single transformer block that takes a sequence of token embeddings and returns the same shape transformed sequence. Then verify your multi-head attention matches PyTorch's reference implementation within float tolerance.

---

## Inputs

- A random tensor `x` of shape `[B=2, T=8, D=64]`.
- Toy vocab embeddings (you can use `nn.Embedding(vocab_size=100, dim=64)`).

---

## Outputs

- `attention.py`: scaled dot-product attention function.
- `multi_head_attention.py`: nn.Module class.
- `transformer_block.py`: nn.Module that runs one full block.
- `forward_pass_demo.py`: a script that runs a forward pass and prints shapes.
- A test that compares your MHA output to `torch.nn.MultiheadAttention` on the same inputs (no causal mask yet — that's week 4).

---

## Tech stack suggestion

- Python 3.11+
- `torch` (no Hugging Face shortcuts this week)
- `pytest` for the equivalence test
- `einops` (optional, for cleaner reshapes)

---

## Step-by-step implementation plan

### Day 1 — Q, K, V intuition + reading
- Read Raschka Ch. 3 + Jay Alammar "Illustrated Transformer".
- No code. Sketch Q·Kᵀ with shapes.

### Day 2 — `attention.py`
- Function `scaled_dot_product_attention(Q, K, V, mask=None)`.
- Returns `(output, attn_weights)`.
- Asserts on shapes.

### Day 3 — `multi_head_attention.py`
- `class MultiHeadAttention(nn.Module)`.
- Splits into `n_heads`, applies attention, concatenates.
- Includes input/output linear projections.
- Write a test: vs `torch.nn.MultiheadAttention` on the same fixed-seed inputs (without dropout, with `batch_first=True`).

### Day 4 — Feed-forward + LayerNorm
- Add `class FFN(nn.Module)` (Linear → GELU → Linear, with optional dropout).
- Implement LayerNorm by hand (no `nn.LayerNorm`); confirm it matches `nn.LayerNorm` to 1e-5.

### Day 5 — `transformer_block.py`
- Pre-norm pattern:
  ```
  x = x + MHA(LN(x))
  x = x + FFN(LN(x))
  ```
- Run `forward_pass_demo.py` end-to-end. Print shapes at every stage.

### Day 6 — Polish + tests
- Clean docstrings.
- `pytest` runs all equivalence + shape tests.
- `code/README.md` complete with sample output.

### Day 7 — Reflect & ship
- Tag `week-03-done`.
- Update tracker.
- LinkedIn post — include one diagram.

---

## Acceptance criteria

- [ ] `attention.py` returns correct shapes; attention rows sum to 1.
- [ ] `multi_head_attention.py` matches `torch.nn.MultiheadAttention` output (atol=1e-5).
- [ ] LayerNorm hand-implementation matches `nn.LayerNorm`.
- [ ] `transformer_block.py` forward pass returns the same `[B, T, D]` shape as input.
- [ ] All tests pass under `pytest`.

---

## Stretch goals

- Add dropout in the canonical positions and verify training-mode behavior.
- Replace LayerNorm with RMSNorm and compare numerically.
- Implement rotary positional embeddings (RoPE).
- Visualize attention weights on a real (resume) sentence.

---

## How to make it portfolio-ready

- Add a hand-drawn block diagram in `code/README.md`.
- Include the `pytest` output showing tests pass.
- Add a "Why each piece exists" section (1 sentence per component).
- Show one attention-weight heatmap on a HireLn sample sentence.
