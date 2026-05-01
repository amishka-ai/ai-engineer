# Week 2 Build Task — Resume↔JD Matcher

## Problem statement

Given a job description, return the top-N most similar resumes from a small corpus, ranked by semantic similarity. Along the way: explore tokenization, embeddings, and toy attention.

---

## Inputs

- 5 synthetic resumes (txt) and 5 synthetic JDs (txt) — store under `data/hireln-samples/`.
- One target JD (chosen at runtime).

---

## Outputs

- A similarity matrix (5×5) printed and saved to CSV.
- Top-3 ranked resumes for any input JD.
- A plot of sinusoidal positional encodings.
- A toy attention demo on a 4-token sentence.

---

## Tech stack suggestion

- Python 3.11+
- `tiktoken` (OpenAI tokenizer)
- `tokenizers` (Hugging Face — train a tiny BPE)
- `sentence-transformers` (embeddings: `all-MiniLM-L6-v2` or `bge-small-en-v1.5`)
- `numpy`, `matplotlib`
- `scikit-learn` (cosine similarity)
- `rich` or `tabulate` for pretty CLI output

---

## Step-by-step implementation plan

### Day 1 — Tokenization
- Read Raschka Ch. 2 + HF tokenizer course Ch. 2.
- Write `tokenize_resumes.py`:
  - Load 5 resumes.
  - Tokenize with `tiktoken` (cl100k_base).
  - Tokenize with HF `bert-base-uncased`.
  - Print: token count, sample tokens.
- Compare token counts and observations.

### Day 2 — Train a tiny BPE
- HF `tokenizers` library.
- Train BPE on the 10 resumes/JDs combined.
- Save the tokenizer locally and tokenize a new JD.
- Note: which words get merged, which split.

### Day 3 — Embeddings
- Read Hands-On Ch. 2 + Jay Alammar's Word2Vec post.
- Write `embed_and_match.py`:
  - Load `sentence-transformers/all-MiniLM-L6-v2`.
  - Embed all 5 resumes + 5 JDs.
  - Compute 5×5 cosine similarity matrix.
  - Print top-3 resumes per JD.

### Day 4 — Positional encoding
- Read Raschka Ch. 3 + Jay Alammar "Illustrated Transformer".
- Write `positional_encoding_demo.py`:
  - Compute sinusoidal positional encodings for sequence of length 64, dim 128.
  - Heatmap with matplotlib.

### Day 5 — Toy attention
- Write `toy_attention.py`:
  - 4-token sequence, embedding dim 8.
  - Random Q, K, V projections.
  - Compute scaled dot-product attention by hand (numpy).
  - Print attention weights matrix.

### Day 6 — HireLn integration
- Add CLI to `embed_and_match.py`:
  - `python embed_and_match.py --jd path/to/jd.txt --top 3`.
- Save results to `results.csv`.
- Write a one-paragraph **interpretation** in `notes.md` of why the top match was the top match.

### Day 7 — Polish + portfolio
- `code/README.md` complete.
- Tag `week-02-done`.
- Update tracker. LinkedIn draft.

---

## Acceptance criteria

- [ ] `tokenize_resumes.py` shows token count + sample tokens for each resume across 2 tokenizers.
- [ ] BPE trained tokenizer saves to disk and can encode/decode.
- [ ] `embed_and_match.py` returns top-3 candidates for at least 2 different JDs.
- [ ] Cosine similarity matrix saved as `results.csv`.
- [ ] Positional encoding heatmap rendered.
- [ ] Toy attention prints sensible attention weights (rows sum to 1).
- [ ] All scripts have CLI usage in `code/README.md`.

---

## Stretch goals

- Add a second embedding model (e.g., `bge-base-en-v1.5`) and compare.
- Add MMR (Maximal Marginal Relevance) to diversify top-K.
- Visualize the embeddings with t-SNE / UMAP.
- Add a simple Streamlit UI: paste a JD → see ranked candidates.
- Build a tiny Flask/FastAPI endpoint: `POST /match` returns ranked list.

---

## How to make it portfolio-ready

- Embed the similarity matrix as a markdown table in the README.
- Add a t-SNE plot showing resumes clustering near related JDs.
- Include "What surprised me" + "What's wrong with this approach" sections.
- Tag the commit. Include a Loom recording (optional).
- HireLn relevance: explicitly note this is the **matching engine v1** — week 7 (RAG) and week 8 (rerank) build on top of it.
