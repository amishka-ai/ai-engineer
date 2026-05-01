# Week 1 Build Task — Neural Net From Scratch + MNIST + Resume Classifier

## Problem statement

You will implement a neural network three times, each at a different abstraction level, and apply the third version to a HireLn-style problem.

1. **Single neuron** in pure numpy with hand-rolled forward + backward.
2. **2-layer MLP in numpy** that classifies MNIST digits at ≥ 90% accuracy.
3. **Same MLP in PyTorch** for comparison + speed.
4. **Tiny text classifier** that distinguishes "resume text" from "non-resume text" — a preview of Week 2's parsing work.

---

## Inputs

- **Single neuron:** 2D points labeled 0/1 (toy dataset — make one up: e.g., `(x1 + x2 > 1) → 1`).
- **MLP:** MNIST training set (60k images, 28×28). Use `torchvision.datasets.MNIST` or `keras.datasets.mnist`.
- **Text classifier:** ~50 short resume snippets (paste from anonymized samples or generate with an LLM) and ~50 non-resume snippets (news headlines, emails, etc.).

---

## Outputs

- A trained `single_neuron.npz` (weights).
- An MLP that prints test accuracy ≥ 90% on MNIST.
- A `text_classifier.py` that classifies a string as "resume" / "not resume" with > 80% on a small held-out set.
- A reproducible `code/README.md` with run instructions.

---

## Tech stack suggestion

- Python 3.11+
- `numpy` (single neuron + MLP)
- `torch` + `torchvision` (PyTorch MLP, MNIST loader)
- `scikit-learn` (TF-IDF features + train/test split for the text classifier)
- `matplotlib` (plot loss curves)
- `uv` or `pip` for dependency management
- Jupyter optional, but commit `.py` files for the final versions

---

## Step-by-step implementation plan

### Day 1 — concepts, no code yet
- Watch 3Blue1Brown NN videos 1–2.
- Read Raschka Ch. 1.
- Sketch a single neuron, MLP architecture, and forward pass.

### Day 2 — read backprop deeply
- Watch 3Blue1Brown NN videos 3–4.
- Read Raschka Ch. 2.
- On paper, derive the gradient of cross-entropy loss for a single-neuron logistic regression.

### Day 3 — `single_neuron.py`
- Implement forward pass: `z = w·x + b`, `y_hat = sigmoid(z)`.
- Implement loss: binary cross-entropy.
- Implement backward pass manually (chain rule).
- Train on toy data. Print loss every epoch.
- Verify with a numpy gradient check.

### Day 4 — `mlp_numpy.py`
- 2-layer MLP: input (784) → hidden (128, ReLU) → output (10, softmax).
- Forward, loss (cross-entropy), backward.
- Train on MNIST mini-batches. Use SGD with momentum or plain SGD.
- Aim for ≥ 90% test accuracy.
- Save loss curve to `loss.png`.

Then write `mlp_torch.py` — same model in PyTorch — and compare.

### Day 5 — `text_classifier.py` (HireLn application)
- Generate / collect ~50 resume snippets, ~50 non-resume snippets.
- TF-IDF vectorize → small MLP → binary classification.
- Goal: ≥ 80% accuracy on held-out test.
- This is foundation for Week 2's embeddings work.

### Day 6 — clean up
- Add docstrings.
- Write `code/README.md` with setup, run, expected output.
- Add one screenshot (loss curve or accuracy table).
- `pip freeze > requirements.txt`.

### Day 7 — reflect & ship
- Push to GitHub.
- Tag `week-01-done`.
- Update `portfolio-tracker.md`.
- Draft LinkedIn post.

---

## Acceptance criteria

- [ ] `single_neuron.py` trains and prints decreasing loss.
- [ ] `mlp_numpy.py` reaches ≥ 90% MNIST test accuracy.
- [ ] `mlp_torch.py` reaches ≥ 95% MNIST test accuracy.
- [ ] `text_classifier.py` reaches ≥ 80% on the small resume/non-resume set.
- [ ] All four scripts run with a single command each.
- [ ] `code/README.md` is complete and tested by re-running on a fresh shell.
- [ ] No copy-pasted code that you can't explain.

---

## Stretch goals

- Implement Adam optimizer manually in numpy.
- Add dropout to the numpy MLP.
- Visualize learned weights of the first layer (image-like patterns on MNIST).
- Replace TF-IDF in `text_classifier.py` with a simple bag-of-words and compare.
- Track experiments with `wandb` or a simple CSV log.

---

## How to make it portfolio-ready

- Include a short paragraph in `code/README.md` titled **"What I learned"** (3–5 sentences).
- Embed a loss curve image.
- Embed a confusion matrix for MNIST.
- Add a section **"What I'd do differently"** (1–2 sentences).
- Add a **"HireLn relevance"** section explaining why text classification is the on-ramp to resume parsing.
- Tag the repo / commit.
