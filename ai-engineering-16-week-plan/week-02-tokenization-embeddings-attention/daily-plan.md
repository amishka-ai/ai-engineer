# Week 2 — Daily Plan (2 hours/day)

---

## Day 1 — Tokenization basics
- **Concept (20):** HF course Ch. 2 video on tokenizers.
- **Reading (35):** Raschka Ch. 2 (tokenization) + HF Ch. 2 article.
- **Build (55):** `tokenize_resumes.py` — load resumes, tokenize with tiktoken + bert-base-uncased, print counts and samples.
- **Reflection (10):** Why does GPT use BPE? Three sentences.

## Day 2 — Train a tiny BPE
- **Concept (20):** Skim BPE algorithm (Hands-On Ch. 1 sidebar).
- **Reading (35):** HF `tokenizers` library docs (BPE tutorial).
- **Build (55):** Train BPE on the 10 resumes/JDs combined; save and reload; encode a new JD.
- **Reflection (10):** Note 5 interesting merges your BPE produced.

## Day 3 — Embeddings
- **Concept (20):** Jay Alammar "Illustrated Word2Vec".
- **Reading (35):** Hands-On Ch. 2.
- **Build (55):** `embed_and_match.py` — embed resumes/JDs, compute similarity matrix, print top-3 per JD.
- **Reflection (10):** Did the rankings make intuitive sense? Where did they fail?

## Day 4 — Positional encoding
- **Concept (20):** Jay Alammar "Illustrated Transformer" (positional encoding section).
- **Reading (35):** Raschka Ch. 3 (positional encoding).
- **Build (55):** `positional_encoding_demo.py` — generate sinusoidal PE; plot heatmap.
- **Reflection (10):** Why sinusoidal? Why not just integer indexes?

## Day 5 — Toy attention
- **Concept (20):** Re-watch first 10 min of "Illustrated Transformer".
- **Reading (35):** Raschka Ch. 3 (attention math).
- **Build (55):** `toy_attention.py` — scaled dot-product attention on a 4-token sequence in numpy. Print Q·Kᵀ, softmax, and final output.
- **Reflection (10):** Sketch which token attended to which.

## Day 6 — HireLn integration & polish
- **Concept (20):** Skim "How to evaluate retrieval" (any short blog).
- **Reading (35):** Re-read your own `notes.md`.
- **Build (55):** Add CLI to `embed_and_match.py`; save results.csv; produce one nice README table.
- **Reflection (10):** Write the "what would break this" paragraph.

## Day 7 — Review & portfolio
- **Concept (20):** Self-test on the 8 interview questions in `notes.md`.
- **Reading (35):** Skim ahead — Raschka Ch. 3 first sections (week 3 prep).
- **Build (55):** Tag `week-02-done`. Push. Update `portfolio-tracker.md`.
- **Reflection (10):** Draft LinkedIn post ≤ 150 words.
