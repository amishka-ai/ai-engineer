# Week 4 — Causal Transformer & Mini-GPT

## Learning objective

By end of week, you have trained a tiny GPT-style model on a small text corpus, generated samples, and can explain causal masking, autoregressive generation, and the training loop end-to-end.

---

## Concepts to understand

- Causal (autoregressive) masking
- Next-token prediction objective
- Cross-entropy loss over vocab
- Training loop: data → forward → loss → backward → step
- Sampling strategies: greedy, temperature, top-k, top-p (nucleus)
- Teacher forcing during training
- Why decoder-only transformers dominate generation

---

## Concept → Resource → Build

| Concept | Resource | Build action |
|---------|----------|--------------|
| Causal masking | Raschka Ch. 4; Karpathy "Let's build GPT" | Add causal mask to your week-3 attention |
| Autoregressive generation | Raschka Ch. 5 | Write `generate.py` with greedy + sampling |
| Training loop | Raschka Ch. 5; Karpathy nanoGPT | Train tiny GPT on a small corpus |
| Sampling strategies | Hands-On Ch. 4 | Implement temperature + top-k + top-p |

---

## Daily 2-hour schedule

See [`daily-plan.md`](./daily-plan.md).

---

## Weekly deliverable

- `mini_gpt.py` — decoder-only transformer (stack of week 3 blocks + causal mask + LM head).
- `train.py` — training loop on a small corpus (Tiny Shakespeare or your own).
- `generate.py` — sampling with greedy / temperature / top-k / top-p.
- `loss_curve.png` — training loss curve.
- A model checkpoint + 5 generated samples committed.

---

## HireLn application

Two concrete deliverables this week:

1. **From-scratch mini-GPT** — proves you understand generation. Toy quality, real understanding.
2. **`interview_questions.py` (API-based)** — calls Claude/GPT to generate **3 interview questions** for a HireLn JD across temperatures `[0.2, 0.7, 1.1]`. Save the table. This is real HireLn-flavored output you'll reuse:
   - Week 11's judge will score variations of this output.
   - Week 15's capstone reuses the prompt as a tool the agent can call.

Why both? The from-scratch version teaches you what's happening inside; the API version produces an artifact HireLn could ship. The from-scratch version *cannot* produce shippable text — too small. Don't conflate the two.

Stretch: train your tiny GPT on a corpus of public job descriptions to see stylistic mimicry emerge (educational only — quality will be terrible at this scale).

---

## Definition of done

- [ ] Mini-GPT trains on a small corpus; loss decreases.
- [ ] `generate.py` produces non-garbage samples (after enough training).
- [ ] Causal mask test: attention is zero above the diagonal.
- [ ] Sampling strategies all produce different outputs from the same prompt.
- [ ] `code/README.md` complete with sample generations.
- [ ] LinkedIn post drafted.

---

## Common mistakes to avoid

- ❌ Forgetting the causal mask — model "cheats" by attending to future tokens, training loss looks great, generation is broken.
- ❌ Wrong loss target — must be `targets = inputs[..., 1:]` and `logits = logits[..., :-1, :]` (shift-by-one).
- ❌ Tying / not tying input embedding and output projection — pick one and be consistent.
- ❌ Using too-large model on tiny data — overfits in 30 seconds, no learning happens.
- ❌ Not setting `model.eval()` during generation.

---

## Portfolio artifact this week

- **GitHub-ready artifact:** `mini_gpt.py` + checkpoint trained to convergence + `samples.txt` showing 5 generations per sampling strategy. Also: `interview_questions.py` — uses an API model (Claude/GPT) to generate 3 interview questions for a HireLn JD across temperatures `[0.2, 0.7, 1.1]`.
- **LinkedIn post hook:** *"Greedy vs top-k vs top-p on the same prompt — and what each one does to interview question quality."*
- **Demo evidence to capture:** side-by-side early-vs-late training samples (~10% steps vs final), the loss curve, and a temperature-sweep table for one JD.
- **Builds on:** Week 3 (transformer block + causal mask added).
- **Feeds into:** All later generation work — you'll know what temperature really does to recruiter-facing copy.

---

## Reflection questions

1. What is the causal mask doing exactly?
2. Why is next-token prediction such a powerful self-supervised objective?
3. What's teacher forcing? Why is it used during training but not generation?
4. Greedy vs top-k vs top-p — when would you pick each?
5. What's the bias of low-temperature sampling? Of high-temperature?
6. How would you change this loop to fine-tune for instruction following (preview of week 5/6)?
7. Why decoder-only vs encoder-decoder for generation?
