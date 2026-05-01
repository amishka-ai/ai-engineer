# Week 13 — Multimodal: CLIP, Image & Video

## Learning objective

By end of week, you can: explain CLIP's architecture and training objective, build an image-text similarity demo, and reason about practical multimodal use cases for HireLn (portfolio analysis, video-interview snippet tagging).

---

## Concepts to understand

- Joint image-text embeddings (CLIP)
- Contrastive training (recap from week 1)
- Vision encoders (ViT basics)
- Multimodal LLMs (GPT-4o, Claude with vision, Gemini)
- Video models — frame sampling, temporal modeling (high-level)
- Practical multimodal use cases

---

## Concept → Resource → Build

| Concept | Resource | Build action |
|---------|----------|--------------|
| CLIP | OpenAI CLIP paper (skim); Hands-On Ch. 9 | Run image-text similarity with `open_clip` |
| ViT | "An Image is Worth 16×16 Words" paper (skim) | Note patches, embeddings, transformer reuse |
| Multimodal LLM API | Anthropic / OpenAI vision docs | Send an image + question to a model |
| Video basics | Generative DL multimodal chapter | Sketch frame sampling pipeline |
| HireLn use case | Your samples | Build a portfolio image search demo |

---

## Daily 2-hour schedule

See [`daily-plan.md`](./daily-plan.md).

---

## Weekly deliverable

Both demos — they answer different HireLn questions and the comparison is half the value:

1. **CLIP-based portfolio image search** (`clip_demo.py`): given a JD's required skills as text, find the candidate portfolio image best matching ("dashboard UI", "production data pipeline", etc.). Cheap, fast, scales to thousands of images.

2. **Multimodal interview snippet tagger** (`vision_llm_demo.py`): given a screenshot of a whiteboard / code, ask Claude/GPT-4o vision to summarize and assess. Slower, more expensive, but actually *understands* the content.

3. **`compare.py`** — same query through both pipelines, side-by-side outputs, cost/latency logged.

Plus: a `multimodal-notes.md` covering core concepts.

---

## HireLn application

- **Portfolio analysis**: candidate uploads images / mockups; HireLn tags them by skill.
- **Video interview tagging**: take key frames from a video; tag topic / sentiment / clarity.
- **Whiteboard / code-screenshot analysis**: summarize a candidate's whiteboard during a live interview.

---

## Definition of done

- [ ] CLIP demo returns sensible top-3 for at least 3 distinct queries on 8+ sample images.
- [ ] Vision-LLM demo returns useful summaries for at least 3 sample screenshots (whiteboard, dashboard, code).
- [ ] `compare.py` runs both pipelines on the same query; cost + latency logged.
- [ ] `multimodal-notes.md` covers CLIP, ViT, vision LLMs, video basics.
- [ ] Privacy section in `report.md` names the line you wouldn't cross.
- [ ] LinkedIn draft + portfolio-tracker updated.

---

## Common mistakes to avoid

- ❌ Using CLIP where a vision LLM is better (and vice versa).
- ❌ Sending huge images uncompressed — costs balloon.
- ❌ Ignoring privacy — candidate visuals are sensitive.
- ❌ Treating video like just "many frames" — temporal context matters.
- ❌ Confusing CLIP (similarity) with vision LLM (understanding).

---

## Portfolio artifact this week

- **GitHub-ready artifact:** `clip_demo.py` (text → top-K portfolio images via `open_clip`) **and** `vision_llm_demo.py` (whiteboard / code screenshot → vision-LLM summary + skill assessment) + `report.md` with a side-by-side comparison.
- **LinkedIn post hook:** *"CLIP for hiring? Mapping job-description skills to candidate portfolio images — and where vision LLMs beat CLIP."*
- **Demo evidence to capture:** top-3 image grid for at least 3 queries + one whiteboard-summary output + per-image cost (vision LLM) for honesty.
- **Builds on:** Week 1 (contrastive learning intuition) + Week 7 (similarity-based retrieval mindset).
- **Feeds into:** Future HireLn surfaces — portfolio search and video-interview tagging (not in capstone, but documented as roadmap).

---

## Reflection questions

1. What does CLIP's contrastive training actually do?
2. When is CLIP the right tool vs a multimodal LLM?
3. Why do vision transformers tile the image into patches?
4. What's the right way to evaluate a multimodal feature?
5. Where would HireLn's privacy concerns peak in multimodal features?
6. How would you design a video-snippet feature without the cost exploding?
