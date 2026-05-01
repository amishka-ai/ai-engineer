# Week 14 — Diffusion Models

## Learning objective

By end of week, you can: explain diffusion models conceptually, contrast them with GANs and LLMs, run a small text-to-image experiment locally or via API, and articulate where generative image / video models fit (or don't) in HireLn.

---

## Concepts to understand

- GANs (high-level recap)
- Diffusion forward + reverse process
- Denoising as a learning signal
- Score-based / DDPM / DDIM (high-level)
- Text-to-image (Stable Diffusion family, FLUX, DALL·E, Imagen)
- Image / video generation difference vs LLMs
- Practical controls: prompt, negative prompt, guidance scale, seed, sampler

---

## Concept → Resource → Build

| Concept | Resource | Build action |
|---------|----------|--------------|
| GAN intuition | Generative DL Ch. on GANs (skim) | Sketch GAN flow |
| Diffusion forward/reverse | Generative DL Ch. on diffusion; Lilian Weng's diffusion blog | Sketch noising/denoising schedule |
| DDPM/DDIM | Lilian Weng's blog | Note how sampler choice changes outputs |
| Text-to-image | HF `diffusers` quickstart | Run a small text-to-image model locally or via API |
| Practical controls | Stable Diffusion docs | Demonstrate guidance scale + seed effects |

---

## Daily 2-hour schedule

See [`daily-plan.md`](./daily-plan.md).

---

## Weekly deliverable

- `diffusion-notes.md` — your own deep notes.
- `text2image_demo.py` — runs a small text-to-image experiment.
- A "controls grid" image: same prompt, varying seed / guidance scale.
- A short writeup: where diffusion fits (or doesn't) in HireLn.

---

## HireLn application

Honest answer: diffusion is **not core** to HireLn today. But useful side-uses:

- Avatar generation for anonymized candidate previews (with care + consent).
- Branded asset generation for recruiter outreach.
- Synthetic image data for testing portfolio-analysis features (week 13).

Treat this week as **breadth + literacy**, not direct product feature.

---

## Definition of done

- [ ] You can explain diffusion forward + reverse in 3 paragraphs without notes.
- [ ] At least 9 text-to-image generations produced and saved (local or API).
- [ ] Composite controls grid (3×3 across seed × CFG) committed as a single image.
- [ ] `report.md` contains a **decision matrix** — one row per candidate HireLn use case (avatars, branded outreach assets, synthetic test data) with a clear go/no-go and one-sentence reasoning.
- [ ] Ethics + licensing paragraph naming the specific line you wouldn't cross (e.g., generated likenesses of real candidates).
- [ ] LinkedIn draft + portfolio-tracker updated.

---

## Common mistakes to avoid

- ❌ Diving into the math without first running anything.
- ❌ Trying to train diffusion from scratch — way out of 2-hour scope.
- ❌ Ignoring licensing on generated images for any product use.
- ❌ Missing the safety / ethical layer for HireLn (deepfake risk, consent).

---

## Portfolio artifact this week

- **GitHub-ready artifact:** `controls_grid.py` producing a 3×3 image grid (seed × CFG × steps) + `report.md` with explicit go/no-go decisions for each candidate HireLn use case (avatars, branded outreach assets, synthetic test data for Week 13's portfolio search) + an ethics/licensing section.
- **LinkedIn post hook:** *"Diffusion vs LLMs — why one writes and the other paints. And why HireLn doesn't need diffusion (yet) — except for one thing."*
- **Demo evidence to capture:** the controls grid image embedded in README + the decision matrix (use case × verdict × reasoning) + one paragraph on the ethical line you wouldn't cross.
- **Builds on:** Week 13 (image embeddings as a contrast).
- **Feeds into:** Literacy — no direct dependency in capstone.

---

## Reflection questions

1. What's the conceptual difference between LLMs and diffusion models?
2. Why does forward = noising actually help learn?
3. GAN vs diffusion — what made diffusion win?
4. What changes between DDPM and DDIM?
5. Where would HireLn responsibly use generative image models, if at all?
6. What licensing / ethical lines must HireLn never cross?
