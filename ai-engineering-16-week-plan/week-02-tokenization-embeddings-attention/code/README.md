# Week 2 — Code

## What lives here

- `tokenize_resumes.py` — multi-tokenizer comparison (tiktoken, HF BERT).
- `train_bpe.py` — train a tiny BPE on resume+JD corpus, save + reload.
- `embed_and_match.py` — embed resumes & JDs, compute similarity matrix, return top-K matches via CLI.
- `positional_encoding_demo.py` — generate + plot sinusoidal positional encoding heatmap.
- `toy_attention.py` — manual scaled dot-product attention in numpy.
- `data/hireln-samples/resumes/` — 5 synthetic resumes (txt).
- `data/hireln-samples/jds/` — 5 synthetic JDs (txt).
- `results.csv` — similarity matrix output.
- `pe_heatmap.png` — positional encoding heatmap.
- `requirements.txt` — pinned deps.

---

## Setup

```bash
cd code
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

`requirements.txt`:

```
tiktoken
tokenizers
transformers
sentence-transformers
numpy
matplotlib
scikit-learn
rich
```

---

## How to run

```bash
# Tokenization comparison
python tokenize_resumes.py

# Train tiny BPE
python train_bpe.py --corpus data/hireln-samples --out tokenizer.json

# Embed + match (HireLn matching v1)
python embed_and_match.py --jd data/hireln-samples/jds/jd_1.txt --top 3

# Positional encoding plot
python positional_encoding_demo.py --seq 64 --dim 128

# Toy attention
python toy_attention.py
```

---

## Expected output

| Script | Expected |
|--------|----------|
| `tokenize_resumes.py` | Per-resume token counts for tiktoken vs BERT; sample tokens printed. |
| `train_bpe.py` | `tokenizer.json` saved; encode/decode roundtrip on a new JD. |
| `embed_and_match.py` | Top-3 ranked candidates with cosine scores in a table; `results.csv` written. |
| `positional_encoding_demo.py` | `pe_heatmap.png` saved; on-screen plot. |
| `toy_attention.py` | Q·Kᵀ printed, softmax-normalized weights printed (rows sum to 1), final output vectors printed. |

---

## How to document results

- After each run, paste the actual output in this README under a `Run log` section.
- Add the similarity matrix as a markdown table.
- Add the positional encoding heatmap inline: `![PE heatmap](./pe_heatmap.png)`.
- One paragraph: "What would break this matcher?" (e.g., resumes with no overlapping vocabulary, JDs with implicit requirements).

---

## HireLn relevance

This is **HireLn matching v1**. Week 7's RAG and Week 8's reranker improve precision. Week 9's agent will *call* this matcher as a tool. Keep the function signature stable so future weeks can import it.
