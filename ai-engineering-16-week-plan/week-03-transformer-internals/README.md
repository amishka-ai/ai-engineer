# Week 3 — Transformer Internals

## Learning objective

By end of week, you can: implement scaled dot-product attention, multi-head attention, and one full transformer block by hand, and explain why each piece exists. You'll be able to read transformer code in any framework without confusion.

---

## Concepts to understand

- Query / Key / Value projections — what they actually represent
- Self-attention math (scaled dot product)
- Cross-attention (preview — encoder-decoder usage)
- Multi-head attention (why split into heads)
- Feed-forward layers (the "thinking" between attention layers)
- LayerNorm (vs BatchNorm; why it matters in transformers)
- Residual / skip connections
- Logits vs probabilities
- Transformer block as the repeated unit

---

## Concept → Resource → Build

| Concept | Resource | Build action |
|---------|----------|--------------|
| Q, K, V | Raschka Ch. 3; Jay Alammar "Illustrated Transformer" | Implement projections + attention scores |
| Scaled dot-product | Raschka Ch. 3 | `attention.py` from scratch |
| Multi-head | Raschka Ch. 3; HF transformers source | Extend to multi-head |
| Feed-forward | Raschka Ch. 4 | Add FFN with GELU |
| LayerNorm | Raschka Ch. 4 | Implement LayerNorm by hand |
| Residual connections | Jay Alammar; Raschka | Add residuals around attention + FFN |
| Transformer block | Raschka Ch. 4 | Compose into one full block |
| Logits | Hands-On Ch. 1; Raschka | Project to vocab; softmax |

---

## Daily 2-hour schedule

See [`daily-plan.md`](./daily-plan.md).

---

## Weekly deliverable

- `attention.py` — scaled dot-product attention.
- `multi_head_attention.py` — multi-head, with shape assertions.
- `transformer_block.py` — full block: pre-norm → MHA → residual → pre-norm → FFN → residual.
- `forward_pass_demo.py` — forward a tiny batch of token embeddings through your block; print shapes.
- An ASCII / hand-drawn diagram of a transformer block in `notes.md`.

---

## HireLn application

This week's concrete artifact: **`attention_heatmap.py` run on a real HireLn JD sentence** (e.g., "Senior Python engineer with FastAPI experience at a Series-B startup"). You'll save a per-head heatmap showing which tokens attend to which.

Why this matters for HireLn:
- **Debug retrieval mistakes (week 7+).** When RAG retrieves the wrong chunk for a JD query, you'll know how to inspect attention weights on the embedding model to localize the failure.
- **Pick model architectures with intent.** Encoder-only (BERT-class) for *understanding* features (parsing, classification); decoder-only (GPT-class) for *generation* (interview questions, summaries); encoder-decoder when input/output are different (translation-like tasks).
- **Read any transformer codebase** used in HireLn dependencies without fear — Hugging Face, sentence-transformers, BGE rerankers, etc.

---

## Definition of done

- [ ] `attention.py` passes a shape and softmax-normalization test.
- [ ] `multi_head_attention.py` matches `torch.nn.MultiheadAttention` output (within float tolerance) on a fixed seed.
- [ ] `transformer_block.py` runs a forward pass without shape errors.
- [ ] You can sketch the block with all components labeled.
- [ ] `code/README.md` with run instructions + sample output.
- [ ] LinkedIn draft.

---

## Common mistakes to avoid

- ❌ Forgetting to scale by √dₖ — softmax saturates, gradients vanish.
- ❌ Wrong dim ordering for multi-head reshape (`[B, T, H, D] → [B, H, T, D]` not the other way).
- ❌ Mixing pre-norm and post-norm without realizing — pick one and stay consistent.
- ❌ Dropout in the wrong place (post-attention is canonical).
- ❌ Forgetting causal masking (it comes in week 4 — flag it now).
- ❌ Not normalizing along the right axis in LayerNorm (it normalizes the feature dim, not the batch).

---

## Portfolio artifact this week

- **GitHub-ready artifact:** `multi_head_attention.py` matching `torch.nn.MultiheadAttention` to 1e-5 tolerance (verified by `pytest`), plus `attention_heatmap.png` showing per-head attention on a real HireLn JD sentence.
- **LinkedIn post hook:** *"I implemented multi-head attention from scratch — and verified it byte-for-byte against PyTorch. Here's the heatmap on a real job description."*
- **Demo evidence to capture:** green pytest output + the attention heatmap image with the JD sentence as a caption.
- **Builds on:** Week 2 attention intuition + tokenization.
- **Feeds into:** Week 4 (mini-GPT stacks your block + adds causal mask).

---

## Reflection questions

1. Why three projections (Q, K, V) rather than one or two?
2. Why scale by √dₖ specifically?
3. What does a single attention head learn vs many heads?
4. Why LayerNorm and not BatchNorm in transformers?
5. What problem do residual connections solve in deep networks?
6. What's the role of the FFN — isn't attention enough?
7. Pre-norm vs post-norm — what changed and why?
8. How would you extend this to cross-attention?
