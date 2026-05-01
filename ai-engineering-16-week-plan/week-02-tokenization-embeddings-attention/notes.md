# Week 2 Notes — Tokenization, Embeddings & Attention

## Concept summary (after reading)

> Five-sentence summary of "how text becomes numbers a transformer can process".

...

---

## My explanation in simple words

### Tokenization
- What it is in 2 sentences: ...
- BPE in plain English: ...
- Why subword tokenization beats word tokenization: ...

### Embeddings
- What they encode: ...
- Why nearby vectors mean similar meanings: ...

### Positional encoding
- The problem it solves: ...
- Sinusoidal vs learned vs RoPE (one line each): ...

### Attention intuition
- "Soft retrieval" explanation: ...
- Q, K, V analogy I like: ...

---

## Important diagrams to draw

- [ ] A sentence broken into BPE tokens with their IDs.
- [ ] An embedding space with similar concepts clustered.
- [ ] Sinusoidal positional encoding heatmap.
- [ ] Attention weight matrix between query and keys.

---

## Key terms

| Term | One-line definition |
|------|---------------------|
| Token | A unit of text the model sees (often a subword) |
| Vocabulary | The fixed set of tokens the model knows |
| Token ID | Integer index into the vocabulary |
| Embedding | A vector representing a token or sentence |
| Cosine similarity | Dot product of L2-normalized vectors; measures angle |
| Positional encoding | Vector that injects order information |
| Query, Key, Value | Three projections of the input used in attention |
| Attention score | Pre-softmax dot product of Q·Kᵀ |
| Self-attention | Q, K, V all come from the same input |

---

## Confusing points

- [ ] Why is the embedding for "bank" the same in "river bank" and "bank account"? (It's not — context shifts it through attention.)
- [ ] Why scale by √dₖ in scaled dot-product attention? (To keep softmax gradients sane.)
- [ ] ...

---

## How this applies to HireLn

- **Resume↔JD matching** is literally an embedding similarity search.
- **Skill extraction** can begin as a token-level operation, but embeddings make it semantic ("Python" ≈ "Pythonic", "ML" ≈ "machine learning").
- Embedding choice affects every downstream feature — this is the most-leveraged decision in HireLn.

---

## Interview-style questions

1. Walk me through how a sentence becomes a tensor in a transformer.
2. Why BPE? What's the alternative and why is it worse?
3. What's a learned vs sinusoidal positional encoding? When would you pick which?
4. Explain attention as soft retrieval.
5. Why not just use word2vec embeddings?
6. What's the smallest open embedding model you'd start with for a resume matcher?
7. How would you evaluate embedding quality without labeled pairs?
8. Why is dot product vs cosine sometimes the same and sometimes different?

---

## End-of-week reflection

**What clicked:** ...
**Still fuzzy:** ...
**HireLn idea unlocked:** ...
**Score 1–5:** ___
