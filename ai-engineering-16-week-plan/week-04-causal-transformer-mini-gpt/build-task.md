# Week 4 Build Task — Train a Tiny GPT

## Problem statement

Build a decoder-only transformer (mini-GPT), train it on a small text corpus, and generate samples with multiple sampling strategies. Use what you built in Week 3 as the base block.

---

## Inputs

- A small text corpus (~1–10 MB):
  - Tiny Shakespeare (Karpathy's classic), OR
  - 100 public job descriptions concatenated, OR
  - A blog corpus you have rights to.
- Tokenizer: train a tiny BPE (reuse from week 2) OR use `tiktoken` for simplicity.

---

## Outputs

- A trained model checkpoint (`mini_gpt.pt`).
- 5 sample generations stored in `samples.txt`.
- A loss curve plot.
- A short qualitative analysis: how does the model improve over training?

---

## Tech stack suggestion

- `torch`
- `tiktoken` or your week-2 BPE
- `tqdm` for progress
- `matplotlib` for plots
- ~6 layers, ~6 heads, embedding dim 192, context length 256 — small enough to train on a laptop in a few minutes.

---

## Step-by-step implementation plan

### Day 1 — Causal masking
- Add `causal_mask=True` flag to your week-3 attention.
- Test: above-diagonal attention weights = 0.

### Day 2 — Mini-GPT architecture
- `mini_gpt.py`:
  - Token embedding + positional embedding.
  - Stack of N transformer blocks (with causal mask).
  - Final LayerNorm.
  - LM head (Linear to vocab size; optionally tied to embedding).

### Day 3 — Training loop
- `train.py`:
  - Load corpus, tokenize, build train/val splits.
  - Sample batches: random offsets, length = context.
  - Forward → cross-entropy on shifted targets → backward → AdamW step.
  - Track train/val loss; save curves.

### Day 4 — Train + iterate
- Train for N steps until val loss plateaus.
- Save checkpoint.
- Plot `loss_curve.png`.

### Day 5 — Generation
- `generate.py`:
  - Load checkpoint.
  - Implement: greedy, temperature, top-k, top-p.
  - Save 5 samples per strategy to `samples.txt`.

### Day 6 — Polish + HireLn touch
- Clean code, docstrings.
- (Stretch) train a second small model on a JD corpus; show that the two models produce stylistically distinct text.

### Day 7 — Reflect & ship
- Tag `week-04-done`. Update tracker. LinkedIn post.

---

## Acceptance criteria

- [ ] Causal mask test passes.
- [ ] Training loss decreases meaningfully.
- [ ] 5 generated samples per sampling strategy committed.
- [ ] `code/README.md` documents how to train + sample.
- [ ] Model size and corpus size documented.

---

## Stretch goals

- Train on a JD corpus and compare output style.
- Add KV caching during generation (preview of week 6).
- Compare your loss curve to nanoGPT on the same data.
- Add learning rate warmup + cosine decay.

---

## How to make it portfolio-ready

- Embed loss curve in README.
- Show 2–3 sample generations at different training steps (early garbage → later coherent).
- Add a paragraph: "Why this is the same architecture as production LLMs (just smaller)".
- HireLn relevance: you can now reason about when to use generation vs retrieval, and how sampling affects recruiter copy.
