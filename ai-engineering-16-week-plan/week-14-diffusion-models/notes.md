# Week 14 Notes — Diffusion Models

## Concept summary

> 5 sentences: what diffusion models are, how they're trained, and how they generate.

...

---

## My explanation in simple words

### Diffusion in a paragraph
Take an image, gradually add Gaussian noise over T steps until it's pure noise. Train a model to **reverse** one step of noising. To generate, start from pure noise and apply the trained model T times.

### GAN vs Diffusion
| | GAN | Diffusion |
|---|-----|-----------|
| Training stability | Hard | Easier |
| Sample quality | Once was SOTA | Now SOTA |
| Mode coverage | Sometimes collapses | Better |
| Inference speed | Fast | Slower (many steps) |
| Controllability | Tricky | Strong (CFG, ControlNet, etc.) |

### LLMs vs Diffusion
- LLM: autoregressive over tokens.
- Diffusion: parallel denoising over a continuous canvas (image / latents).
- Both are "iterative refinement" but in different spaces.

### Practical controls
| Control | Effect |
|---------|--------|
| Prompt | What to draw |
| Negative prompt | What to avoid |
| Guidance scale (CFG) | How tightly to follow prompt |
| Seed | Reproducibility |
| Sampler / steps | Speed vs quality tradeoff |

---

## Diagrams to draw

- [ ] Forward (noising) + reverse (denoising) process.
- [ ] DDPM vs DDIM sampling step.
- [ ] Latent diffusion architecture (VAE + UNet + text encoder).
- [ ] Controls grid plan.

---

## Key terms

| Term | One-line definition |
|------|---------------------|
| Diffusion | Generative model that denoises gradually |
| Forward process | Adds noise over T steps |
| Reverse process | Trained model removes noise |
| DDPM | Denoising Diffusion Probabilistic Model |
| DDIM | Denoising Diffusion Implicit Model — faster sampler |
| Latent diffusion | Diffuse in compressed latent space (Stable Diffusion) |
| CFG | Classifier-Free Guidance |
| ControlNet | Add structural control (poses, edges) |

---

## Confusing points

- [ ] Why does noising → denoising teach a useful generative model?
- [ ] Why latent diffusion vs pixel diffusion?
- [ ] How does CFG actually combine conditional + unconditional outputs?

---

## How this applies to HireLn

- **Honestly: not core.** Resume / interview / decision are text-first.
- **Edge cases**: branded asset generation, anonymized avatars, synthetic test data.
- **Risks**: deepfakes, biased generation, copyrighted training data — all reasons to be cautious.

---

## Interview-style questions

1. Walk me through diffusion training in one paragraph.
2. Why latent diffusion over pixel diffusion?
3. What's CFG?
4. GAN vs diffusion in 3 bullets.
5. LLM vs diffusion in 3 bullets.
6. Where would HireLn responsibly use generative imagery?

---

## End-of-week reflection

**What clicked:** ...
**Still fuzzy:** ...
**Score 1–5:** ___
