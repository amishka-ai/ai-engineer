# Week 13 Notes — Multimodal, CLIP, Image/Video

## Concept summary

> 5 sentences: CLIP, vision LLMs, where multimodal fits in product.

...

---

## My explanation in simple words

### CLIP (one paragraph)
A two-tower model — image encoder + text encoder — trained with contrastive loss to put matching image-text pairs near each other in a shared space. At inference: encode any image and any text; cosine similarity tells you how well they match.

### ViT (vision transformer) basics
- Image cut into 16×16 patches.
- Each patch flattened + projected → "token" embedding.
- Transformer applied as in NLP.
- A class token aggregates the image representation.

### CLIP vs vision LLM (when to pick which)
| Need | Pick |
|------|------|
| "Which image best matches this caption?" | CLIP |
| "Describe / extract / answer about this image" | Vision LLM |
| "Tag thousands of images by topic" | CLIP (cheap) |
| "Summarize a candidate's whiteboard" | Vision LLM |

### Video basics
- Sample frames (e.g., 1 fps).
- Encode frames (CLIP or vision LLM).
- Aggregate (attention or simple pooling) to get a video-level rep.
- Temporal modeling adds order (Video-CLIP, etc.).

---

## Diagrams to draw

- [ ] CLIP two-tower architecture + contrastive loss.
- [ ] ViT patch tokenization.
- [ ] Vision-LLM pipeline (image → encoder → projection → LLM).
- [ ] Video frame sampling + aggregation.

---

## Key terms

| Term | One-line definition |
|------|---------------------|
| CLIP | Contrastive Language-Image Pretraining |
| Bi-encoder | Two encoders sharing an embedding space |
| ViT | Vision Transformer |
| Patch | Fixed-size sub-square of an image used as a token |
| Vision LLM | Multimodal LLM that ingests images |
| Frame sampling | Picking a subset of frames from a video |
| Multimodal embedding | Vector representing image / text / audio in shared space |

---

## Confusing points

- [ ] Why does CLIP work so well from just contrastive pretraining?
- [ ] When does fine-tuning CLIP make sense?
- [ ] How do vision LLMs combine pixels with tokens internally?

---

## How this applies to HireLn

- Candidate portfolio search by skill (CLIP).
- Whiteboard / screenshot understanding (vision LLM).
- Video interview tagging (frame sampling + vision LLM or CLIP).
- Privacy: any biometric info (faces) needs explicit consent + careful storage.

---

## Interview-style questions

1. Walk me through CLIP training.
2. When is CLIP preferable to a vision LLM?
3. Why patches in ViT?
4. How would you cap multimodal cost in production?
5. What's the simplest video tagging pipeline?
6. What multimodal eval would you build for HireLn?

---

## End-of-week reflection

**What clicked:** ...
**Still fuzzy:** ...
**Score 1–5:** ___
