# Week 1 — Neural Networks & Learning Basics

## Learning objective

By the end of this week, you can: explain what a neural network actually does, train one from scratch on MNIST, and articulate the difference between supervised, self-supervised, contrastive, and reinforcement learning — well enough to know *why* an LLM is trained the way it is.

---

## Concepts to understand

- Parameters, weights, biases — what's actually being learned
- Activation functions (ReLU, sigmoid, tanh, softmax) — why non-linearities matter
- Loss functions (MSE, cross-entropy) — how to measure "wrong"
- Forward pass, backward pass (backpropagation)
- Gradient descent + variants (SGD, Adam)
- Supervised learning
- Self-supervised learning (and why this is how LLMs are pretrained)
- Contrastive learning (CLIP, SimCLR — preview for week 13)
- Reinforcement learning (the basics — RLHF preview for week 5)
- Scaling laws (Kaplan, Chinchilla — why bigger ≠ always better)

---

## Concept → Resource → Build

| Concept | Resource | Build action |
|---------|----------|--------------|
| Neurons, weights, activations | Raschka Ch. 1; 3Blue1Brown video 1 | Implement a single neuron in numpy |
| Forward pass | Raschka Ch. 2; 3Blue1Brown video 2 | Forward pass through 2-layer net |
| Loss + backprop | Raschka Ch. 2; 3Blue1Brown video 3 | Implement backprop manually |
| Gradient descent | Raschka Ch. 2 | Train your network on a toy dataset |
| Supervised vs self-supervised | AI Engineering Ch. 1 | Read + write a 1-paragraph summary |
| Contrastive + RL | AI Engineering Ch. 1 | Sketch RLHF flow on paper |
| Scaling laws | AI Engineering Ch. 1; Chinchilla blog | Add notes to `notes.md` |

---

## Daily 2-hour schedule

See [`daily-plan.md`](./daily-plan.md) for the full day-by-day breakdown.

| Day | Focus |
|-----|-------|
| 1 | Concept overview — what is a neural net |
| 2 | Backprop deep dive |
| 3 | Build single-neuron + 2-layer numpy net |
| 4 | Train on MNIST (numpy then torch) |
| 5 | Apply: train tiny classifier on resume vs non-resume text |
| 6 | Debug + clean up + write `code/README.md` |
| 7 | Reflection + LinkedIn note + portfolio-tracker update |

---

## Weekly deliverable

A `code/` folder containing:
1. `neuron.py` — a single neuron with forward + backward by hand.
2. `mlp_numpy.py` — a 2-layer MLP from scratch in numpy that hits ≥ 90% on MNIST.
3. `mlp_torch.py` — same model in PyTorch for comparison.
4. `text_classifier.py` — toy "is this text a resume?" classifier (HireLn application).
5. `code/README.md` — how to run, expected accuracy, screenshots.

---

## HireLn application

You won't ship anything user-facing this week. You're earning the right to trust models later. Specifically:

- You'll know what "training" means when later weeks fine-tune for HireLn.
- You'll understand why an LLM can be wrong without being broken.
- The `text_classifier.py` is a tiny preview of week 2's resume parsing.

---

## Definition of done

- [ ] MNIST numpy MLP trains to ≥ 90% accuracy.
- [ ] You can explain backprop in 3 paragraphs without notes.
- [ ] You can describe the 4 learning paradigms (supervised, self-supervised, contrastive, RL) with one example each.
- [ ] `code/README.md` lets a stranger run your code.
- [ ] `notes.md` has at least 1 hand-drawn diagram.
- [ ] LinkedIn post drafted.
- [ ] `portfolio-tracker.md` updated.

---

## Common mistakes to avoid

- ❌ Using Keras `model.fit()` and skipping the manual backprop. **Do the manual one first.** The pain is the lesson.
- ❌ Treating activation functions as magic. Try replacing ReLU with linear and watch performance collapse.
- ❌ Skipping the math because "I'll learn it later." You won't. Read the math once, slowly, this week.
- ❌ Confusing self-supervised with unsupervised. Self-supervised = creating labels from the data itself (next-token prediction). Unsupervised = no labels at all (clustering).

---

## Portfolio artifact this week

- **GitHub-ready artifact:** `mlp_numpy.py` hitting ≥ 90% on MNIST (with committed `loss.png`), plus `text_classifier.py` — your first HireLn preview (resume vs non-resume on TF-IDF features).
- **LinkedIn post hook:** *"I trained a neural net from scratch in numpy — here's the one diagram that finally made backprop click."*
- **Demo evidence to capture:** terminal screenshot showing ≥ 90% MNIST test accuracy + the loss curve image + a confusion matrix on the resume classifier.
- **Builds on:** nothing — first week.
- **Feeds into:** Week 2 (your `text_classifier.py` becomes the on-ramp to embedding-based matching).

---

## Reflection questions

1. Why does a network need non-linear activations? What if every layer were linear?
2. What's the actual chain rule step in backprop for a 2-layer net?
3. Why does cross-entropy work better than MSE for classification?
4. What's the difference between learning rate and gradient magnitude?
5. Why is self-supervised learning the foundation of modern LLMs?
6. What did Chinchilla scaling laws change about how we train models?
7. If HireLn fine-tunes a small model on resumes, would you use supervised or self-supervised training?
