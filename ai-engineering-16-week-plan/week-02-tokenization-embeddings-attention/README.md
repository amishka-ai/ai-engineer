# Week 2 — Tokenization, Embeddings & Attention Intuition

## Learning objective

By end of week, you can: explain what a token is, how text becomes numbers, what an embedding represents geometrically, why attention is "soft retrieval", and apply this to a real HireLn task — comparing a resume against a JD using embeddings.

---

## Concepts to understand

- Tokenization (word-level, BPE, WordPiece, SentencePiece)
- Vocabulary & token IDs
- Embeddings (what they are, what they encode)
- Vector similarity (cosine, dot product, Euclidean)
- Positional encoding (sinusoidal, learned, RoPE — preview)
- Attention intuition: query, key, value as soft retrieval

---

## Concept → Resource → Build

| Concept | Resource | Build action |
|---------|----------|--------------|
| Tokenization basics | Raschka Ch. 2; HF LLM course Ch. 2 | Tokenize 5 resumes with `tiktoken` and `tokenizers` |
| BPE deep dive | Hands-On LLMs Ch. 1; tiktoken docs | Train a tiny BPE tokenizer on resume text |
| Embeddings | Jay Alammar "Illustrated Word2Vec"; Hands-On Ch. 2 | Generate embeddings for 5 resumes + 5 JDs (use `sentence-transformers`) |
| Cosine similarity | Hands-On Ch. 2 | Build resume↔JD similarity matrix |
| Positional encoding | Raschka Ch. 3; Jay Alammar "Illustrated Transformer" | Sketch sinusoidal encoding; plot it |
| Attention intuition | Jay Alammar "Illustrated Transformer" | Implement toy attention by hand |

---

## Daily 2-hour schedule

See [`daily-plan.md`](./daily-plan.md).

---

## Weekly deliverable

A `code/` folder with:
1. `tokenize_resumes.py` — tokenizer comparison across BPE / tiktoken / HF tokenizer.
2. `embed_and_match.py` — embed resumes + JDs, compute similarity matrix, return top-3 matches.
3. `positional_encoding_demo.py` — generate + plot sinusoidal positional encodings.
4. `toy_attention.py` — minimal scaled dot-product attention by hand on tiny matrices.
5. A populated `data/hireln-samples/` (resumes, JDs).

---

## HireLn application

This is **HireLn matching v1**: given a JD, rank candidates by semantic similarity. The artifact is the bones of the matching engine.

- Input: 1 JD, 5 candidate resumes.
- Output: ranked list with cosine similarity scores.

---

## Definition of done

- [ ] You can articulate the difference between BPE, WordPiece, and SentencePiece in 2 sentences.
- [ ] `embed_and_match.py` returns sensible top-3 candidates for at least 2 different JDs.
- [ ] You've sketched query/key/value attention on paper.
- [ ] `code/README.md` complete with a sample similarity matrix.
- [ ] `data/hireln-samples/` committed (synthetic only, no real PII).
- [ ] LinkedIn post drafted.

---

## Common mistakes to avoid

- ❌ Using a generic embedding model when a sentence-level model is more appropriate. Start with `all-MiniLM-L6-v2` or `bge-small-en`.
- ❌ Comparing token embeddings instead of pooled sentence/document embeddings.
- ❌ Forgetting to L2-normalize before computing cosine similarity (or just use cosine which handles it).
- ❌ Treating tokenization as "split on spaces". BPE merges are the whole point.
- ❌ Skipping positional encoding because "the model handles it" — you need to understand why it's needed.

---

## Portfolio artifact this week

- **GitHub-ready artifact:** `embed_and_match.py` CLI — given a JD, returns top-3 ranked resumes with cosine scores; commits a 5×5 similarity matrix as `results.csv`.
- **LinkedIn post hook:** *"How a hiring platform decides if a resume matches a JD — embeddings explained with an actual matrix."*
- **Demo evidence to capture:** the 5×5 similarity matrix as a markdown table + CLI screenshot showing ranked candidates for one JD + a t-SNE plot (stretch).
- **Builds on:** Week 1's text-classification mindset.
- **Feeds into:** Week 7 (RAG retrieval reuses these embeddings) and Week 9 (agent calls `match_candidates` as a tool).

---

## Reflection questions

1. Why does GPT use BPE instead of word-level tokenization?
2. What does an embedding actually encode?
3. Why is cosine similarity preferred over Euclidean for embeddings?
4. What's the geometric difference between random vectors and well-trained embeddings?
5. Why do transformers need positional encoding at all?
6. In attention, what role does the query play vs the key vs the value?
7. If two candidates have similar embeddings to the JD but only one is qualified, what's likely missing from this approach?
