# Week 3 — Resources

## Primary reading
- **Build a Large Language Model From Scratch — Raschka Ch. 3 + Ch. 4** (attention, multi-head, blocks).
- **Jay Alammar — "The Illustrated Transformer"** (the canonical visual explainer).
- **Hugging Face Transformers source** — read `modeling_bert.py` `BertSelfAttention` for a reference implementation.

## Secondary reading
- **Karpathy — "Let's build GPT" (YouTube)** — first 30 min focus on attention.
- **Hands-On LLMs Ch. 1** — block-level overview.
- **"Pre-LN vs Post-LN Transformers"** (paper / explainer blog).

## Optional
- **RMSNorm paper** (Zhang & Sennrich).
- **RoPE paper** (Su et al.) — preview if time permits.
- **FlashAttention paper (Dao et al.)** — for context on what production attention looks like.

## Code references
- `torch.nn.MultiheadAttention` source.
- `torch.nn.LayerNorm` source.
- `einops.rearrange` patterns for multi-head reshapes.

## Search terms
- "scaled dot product attention math"
- "why √d_k attention"
- "multi-head attention reshape pattern"
- "pre-norm vs post-norm transformer"
- "layer normalization vs batch normalization"
- "torch.nn.MultiheadAttention batch_first"
- "transformer block diagram"
