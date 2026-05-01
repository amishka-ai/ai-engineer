# Week 13 — Code

## What lives here

- `images/` — 8–12 sample images.
- `captions.json` — text-image pairings.
- `clip_demo.py` — text → top-K images via CLIP.
- `vision_llm_demo.py` — image → vision LLM analysis.
- `compare.py` — same query through both pipelines.
- `report.md` — sample queries, screenshots, observations.

---

## Setup

```bash
cd code
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

`requirements.txt`:
```
open_clip_torch
torch
Pillow
anthropic
openai
matplotlib
rich
python-dotenv
```

---

## How to run

```bash
# CLIP top-3 images for a query
python clip_demo.py --query "system architecture diagram" --top 3

# Vision LLM on a single image
python vision_llm_demo.py --image images/whiteboard_01.jpg

# Side-by-side compare
python compare.py --query "code on whiteboard"
```

---

## Expected output

| Script | Expected |
|--------|----------|
| `clip_demo.py` | Top-K image filenames + cosine scores; image grid saved. |
| `vision_llm_demo.py` | Multi-paragraph summary + skill assessment. |
| `compare.py` | Side-by-side outputs from both approaches. |

---

## How to document results

- Embed at least 3 image grids in `report.md`.
- Include both successes and failures for each approach.
- Cost per call for vision LLM.

---

## HireLn relevance

Future capability: portfolio search, whiteboard summarization, video interview tagging. This is exploratory — not yet shipping in HireLn capstone (week 15).
