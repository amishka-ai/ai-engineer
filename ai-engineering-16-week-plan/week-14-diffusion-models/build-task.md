# Week 14 Build Task — Text-to-Image + Controls Grid

## Problem statement

Run a small text-to-image experiment, vary practical controls (seed, guidance scale, sampler/steps), and produce a "controls grid" image. Build literacy, not a product feature.

---

## Inputs

- 3–5 prompts (e.g., "abstract recruitment poster, minimalist, blue and white").
- Variations across:
  - Seed: at least 3.
  - CFG scale: 3 / 7 / 12.
  - Steps: 20 / 30.

---

## Outputs

- Generated images saved under `outputs/`.
- A composite "controls grid" image (matplotlib subplots).
- A `report.md` summarizing observations.

---

## Tech stack suggestion

Two viable paths — pick based on hardware:

### Path A: Local with `diffusers` (needs GPU or fast Mac)
- `diffusers`, `transformers`, `torch`.
- Models: `stabilityai/stable-diffusion-2-1`, `stabilityai/sdxl-turbo` (fast), or `runwayml/stable-diffusion-v1-5`.

### Path B: Hosted API
- Use a hosted text-to-image API (Replicate, Together AI, Vercel AI Gateway, Stability API, etc.).

---

## Step-by-step implementation plan

### Day 1 — Concepts
- Read Generative DL diffusion chapter.
- Skim Lilian Weng's diffusion blog.

### Day 2 — Setup
- Path A: install `diffusers`, download a small model.
- Path B: get API key + sample call.

### Day 3 — First generation
- Run the simplest possible prompt.
- Save image.

### Day 4 — Controls grid
- Loop over seed × CFG × steps.
- Save 9–12 images.

### Day 5 — Composite + observations
- Build a matplotlib grid of variants.
- Note which knob shifted output most dramatically.

### Day 6 — HireLn fit & limits
- Write the "where this fits / doesn't" section in `report.md`.
- Note ethical / licensing considerations.

### Day 7 — Reflect & ship
- Tag `week-14-done`. Update tracker. LinkedIn post.

---

## Acceptance criteria

- [ ] At least 9 generated images committed.
- [ ] Controls grid composite saved.
- [ ] `report.md` describes effect of each control.
- [ ] HireLn fit / non-fit section.

---

## Stretch goals

- Try a video model API (e.g., short clip generation).
- Try a ControlNet-style conditioning (pose, edge map).
- Compare 2 different open models on the same prompt grid.

---

## How to make it portfolio-ready

- Embed the grid image in the README.
- One sentence per control explaining its effect.
- Honest take: "Diffusion isn't HireLn's main need, but here's how I'd use it ethically."
