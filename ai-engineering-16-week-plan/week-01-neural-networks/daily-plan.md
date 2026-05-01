# Week 1 — Daily Plan (2 hours/day)

Each day = 20 min concept + 35 min reading + 55 min build + 10 min reflection.

---

## Day 1 — What is a neural network?

- **Concept (20):** Watch 3Blue1Brown NN video 1 ("But what is a neural network?").
- **Reading (35):** Raschka Ch. 1 — high-level intro.
- **Build (55):** No code today. Sketch by hand:
  - Single neuron with weights and bias.
  - 2-layer MLP architecture.
  - Forward pass labeled with shapes.
- **Reflection (10):** Write a 5-sentence "what is a neural network" entry in `notes.md`.

---

## Day 2 — Backprop, the actual math

- **Concept (20):** 3Blue1Brown video 3 ("What is backpropagation really doing?").
- **Reading (35):** Raschka Ch. 2 — focus on the gradient derivations.
- **Build (55):** On paper, derive ∂L/∂w for a single sigmoid neuron with binary cross-entropy. Then compare to the formula in the book.
- **Reflection (10):** Add to `notes.md`: "the chain rule in backprop is...".

---

## Day 3 — Single neuron in numpy

- **Concept (20):** Re-skim 3Blue1Brown video 4 (calculus intuition).
- **Reading (35):** Raschka Ch. 2 code section.
- **Build (55):** Implement `single_neuron.py`:
  - Forward, BCE loss, backward, SGD step.
  - Train on toy 2D dataset.
  - Confirm decreasing loss.
- **Reflection (10):** Note any bug you hit and how you found it.

---

## Day 4 — MLP on MNIST

- **Concept (20):** Watch any short MNIST walkthrough (Karpathy's micrograd intro is great).
- **Reading (35):** Raschka Ch. 2 — multi-layer + cross-entropy section.
- **Build (55):** Implement `mlp_numpy.py`:
  - 784 → 128 (ReLU) → 10 (softmax).
  - Mini-batch SGD.
  - Run for a few epochs; aim ≥ 90% test accuracy.
  - If time allows, also write `mlp_torch.py`.
- **Reflection (10):** Record final accuracy. Note which hyperparameter mattered most.

---

## Day 5 — HireLn application: resume vs non-resume classifier

- **Concept (20):** Read AI Engineering Ch. 1 — types of learning.
- **Reading (35):** Raschka Ch. 2 last sections + a short TF-IDF tutorial.
- **Build (55):** Implement `text_classifier.py`:
  - Collect / generate ~50 resume snippets, ~50 non-resume snippets.
  - TF-IDF → small MLP → binary classify.
  - Aim ≥ 80% accuracy on a small held-out set.
- **Reflection (10):** Note where it fails (e.g., resumes that look like emails).

---

## Day 6 — Clean up & document

- **Concept (20):** Skim AI Engineering Ch. 1 sections on scaling laws + RLHF preview.
- **Reading (35):** Re-read your own `notes.md` and tighten.
- **Build (55):** Polish:
  - Docstrings on every function.
  - `code/README.md` with: setup, run command, expected output.
  - `requirements.txt` from `pip freeze`.
  - Loss curve `loss.png`.
- **Reflection (10):** What would a stranger struggle with running this?

---

## Day 7 — Review & portfolio note

- **Concept (20):** Answer the 10 interview-style questions in `notes.md` from memory.
- **Reading (35):** Skim Karpathy's "A Recipe for Training Neural Networks" blog.
- **Build (55):** 
  - `git tag week-01-done`.
  - Push to GitHub.
  - Update `portfolio-tracker.md` row for Week 1.
- **Reflection (10):** Write the LinkedIn draft (≤ 150 words). Set up Week 2's reading on your Kindle/iPad.
