# Week 3 Notes — Transformer Internals

## Concept summary

> 5-sentence summary of "what one transformer block does to a sequence of token embeddings".

...

---

## My explanation in simple words

### Q, K, V (one paragraph)
...

### Scaled dot product (and why √dₖ)
...

### Multi-head attention (why split)
...

### LayerNorm vs BatchNorm
...

### Residual connections
...

### FFN: the "thinking" step
...

---

## Diagrams to draw

- [ ] Q·Kᵀ scoring with shapes labeled.
- [ ] Multi-head split → process → concat.
- [ ] Full transformer block (pre-norm + residuals).
- [ ] Tensor shape evolution through a block.

---

## Key terms

| Term | One-line definition |
|------|---------------------|
| Q / K / V | Three linear projections of the input — query, key, value |
| Attention score | `Q·Kᵀ / √dₖ` |
| Softmax weights | Row-normalized attention scores |
| Head | Independent attention computation in a slice of the embedding dim |
| FFN | Position-wise feed-forward (Linear → GELU → Linear) |
| LayerNorm | Normalization across feature dim, per token |
| Residual | `x + f(x)` skip path |
| Logits | Pre-softmax scores (any layer that outputs over vocab) |

---

## Confusing points

- [ ] Why does Q come from the same input as K and V in self-attention?
- [ ] What's the geometric meaning of "attention head"?
- [ ] When would I use cross-attention?

---

## How this applies to HireLn

- HireLn uses transformer-based encoders for embeddings (week 2) and decoders for generation (week 4).
- Knowing block internals = ability to **debug bad outputs** later (e.g., why a JD-matching model misses a skill).
- Cross-attention preview matters for any future encoder-decoder features (e.g., generating an interview summary from a transcript).

---

## Interview-style questions

1. What does multi-head buy you over single-head with bigger dim?
2. Walk me through the shape evolution of a `[B, T, D]` input through a block.
3. Why do we sometimes use rotary positional embeddings instead of sinusoidal?
4. Why pre-norm in modern LLMs?
5. Where does dropout go in a transformer block?
6. What's the parameter count of a transformer block of size D, H heads, FFN multiplier 4?

---

## End-of-week reflection

**What clicked:** ...
**Still fuzzy:** ...
**Score 1–5:** ___
