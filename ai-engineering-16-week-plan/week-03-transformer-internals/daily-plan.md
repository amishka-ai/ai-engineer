# Week 3 — Daily Plan (2 hours/day)

## Day 1 — Q, K, V intuition
- **Concept (20):** Re-watch first 15 min of Jay Alammar "Illustrated Transformer".
- **Reading (35):** Raschka Ch. 3 — sections on Q, K, V.
- **Build (55):** No code. Sketch Q·Kᵀ on paper. List 5 questions.
- **Reflection (10):** Write a 1-paragraph "what is attention".

## Day 2 — Scaled dot-product attention
- **Concept (20):** Re-read Jay Alammar attention section.
- **Reading (35):** Raschka Ch. 3 — scaled dot product math.
- **Build (55):** `attention.py` — implement `scaled_dot_product_attention(Q, K, V, mask=None)`.
- **Reflection (10):** Verify rows of attention weights sum to 1.

## Day 3 — Multi-head attention
- **Concept (20):** HF transformers source — read `MultiHeadAttention` class.
- **Reading (35):** Raschka Ch. 3 — multi-head section.
- **Build (55):** `multi_head_attention.py` + equivalence test vs `torch.nn.MultiheadAttention`.
- **Reflection (10):** Why multi-head? 3 sentences.

## Day 4 — FFN + LayerNorm
- **Concept (20):** Re-read Raschka on LayerNorm.
- **Reading (35):** Raschka Ch. 4 — feed-forward + normalization.
- **Build (55):** `ffn.py` + `layernorm.py` (hand-rolled). Compare LayerNorm to `nn.LayerNorm`.
- **Reflection (10):** What axis does LayerNorm normalize over? Why?

## Day 5 — Full transformer block
- **Concept (20):** Sketch full block on paper.
- **Reading (35):** Raschka Ch. 4 — block composition.
- **Build (55):** `transformer_block.py` (pre-norm). `forward_pass_demo.py` to print shapes.
- **Reflection (10):** Where does dropout go? Why?

## Day 6 — Polish + tests + HireLn touchpoint
- **Concept (20):** Skim "Pre-LN vs Post-LN transformers" (paper or blog).
- **Reading (35):** Re-read Raschka Ch. 4 cleanly.
- **Build (55):** `pytest` suite. Visualize attention weights on one HireLn resume sentence.
- **Reflection (10):** Note the most surprising tensor shape.

## Day 7 — Review & portfolio
- **Concept (20):** Self-test on the 8 reflection questions.
- **Reading (35):** Skim Raschka Ch. 5 (preview week 4).
- **Build (55):** Tag `week-03-done`. Update tracker. Push.
- **Reflection (10):** LinkedIn post drafted (diagram-led).
