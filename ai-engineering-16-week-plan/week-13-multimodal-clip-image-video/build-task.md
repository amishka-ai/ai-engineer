# Week 13 Build Task — Multimodal Demo (CLIP + Vision LLM)

## Problem statement

Build two small demos:

1. **CLIP image-text similarity** for "candidate portfolio image" matching.
2. **Vision-LLM screenshot analysis** for "whiteboard / code screenshot summarization".

---

## Inputs

- 8–12 sample images (use Unsplash / public-domain). Mix of:
  - UI / dashboard screenshots.
  - Code on a whiteboard.
  - Architecture diagrams.
  - System metrics dashboards.
  - Random non-tech images (negatives).
- Short text captions / queries.

---

## Outputs

- `clip_demo.py` — CLI: text query → ranked images.
- `vision_llm_demo.py` — CLI: image path → summary + assessment via Claude / GPT-4o vision.
- `report.md` — sample queries + outputs.

---

## Tech stack suggestion

- `open_clip_torch` (open-source CLIP).
- `Pillow` for image loading.
- `anthropic` (with vision support) or `openai`.
- `numpy`, `matplotlib` for visualization.

---

## Step-by-step implementation plan

### Day 1 — CLIP basics
- Skim CLIP paper.
- Read Hands-On Ch. 9 (multimodal).
- Run `open_clip` example notebook.

### Day 2 — Image dataset
- Curate 8–12 images.
- Write captions for each (used as ground-truth pairings).

### Day 3 — `clip_demo.py`
- Encode all images.
- For a query string, encode → cosine similarity → return top-3 images.

### Day 4 — Vision LLM
- Send screenshots to Anthropic/OpenAI vision API.
- Prompt: "Describe what's shown. Estimate the engineering skill demonstrated. Note any concerns."

### Day 5 — Compare CLIP vs vision LLM on the same task
- For "show me a system architecture diagram": which approach works better?
- Document failure modes.

### Day 6 — Polish + HireLn frame
- Write `report.md` with screenshots embedded.
- Discuss product implications.

### Day 7 — Reflect & ship
- Tag `week-13-done`. Update tracker. LinkedIn post.

---

## Acceptance criteria

- [ ] CLIP demo returns sensible top-3 for at least 3 queries.
- [ ] Vision LLM demo returns useful summaries for 3 screenshots.
- [ ] Cost per call logged.
- [ ] Side-by-side CLIP vs vision LLM at least once.
- [ ] Privacy considerations documented.

---

## Stretch goals

- Build a tiny video demo: sample frames → CLIP → tags.
- Try `siglip` or `EVA-CLIP` and compare.
- Wrap as a tool the agent can call (week 9/10).
- Build a Streamlit demo (drag image, get tags + summary).

---

## How to make it portfolio-ready

- Embed screenshots in the README.
- Include CLIP top-3 grids visualized.
- Discussion: "what's hard about going from this demo to a real HireLn feature".
- HireLn relevance: future capability for portfolio + video interview features.
