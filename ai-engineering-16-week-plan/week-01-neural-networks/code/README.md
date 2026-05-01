# Week 1 — Code

## What lives here

By end of week, this folder should contain:

- `single_neuron.py` — one neuron, forward + backward by hand, trained on a toy 2D dataset.
- `mlp_numpy.py` — 2-layer MLP from scratch in numpy, trained on MNIST.
- `mlp_torch.py` — same architecture using PyTorch, for comparison.
- `text_classifier.py` — TF-IDF + small MLP that classifies "resume" vs "not resume" (HireLn application).
- `data/` — local MNIST cache; resume/non-resume snippets in CSV or txt.
- `loss.png` — training loss curve from `mlp_numpy.py`.
- `requirements.txt` — pinned dependencies.

---

## Setup

```bash
cd code
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Dependencies you'll need:

```txt
numpy
torch
torchvision
scikit-learn
matplotlib
```

---

## How to run

```bash
# 1. Single neuron on toy data
python single_neuron.py

# 2. Numpy MLP on MNIST (downloads dataset on first run)
python mlp_numpy.py

# 3. PyTorch MLP on MNIST
python mlp_torch.py

# 4. Resume vs non-resume classifier
python text_classifier.py --train data/resume_samples.csv
python text_classifier.py --predict "Senior Software Engineer with 8 years experience..."
```

---

## Expected output

| Script | Expected result |
|--------|-----------------|
| `single_neuron.py` | Loss decreases over epochs; final accuracy on toy data ~100%. |
| `mlp_numpy.py` | Test accuracy ≥ 90% on MNIST. `loss.png` produced. |
| `mlp_torch.py` | Test accuracy ≥ 95% on MNIST. Trains noticeably faster than numpy version. |
| `text_classifier.py` | ≥ 80% accuracy on small held-out set; CLI predict returns label + confidence. |

---

## How to document results

In this README, after each run, append a short section:

```markdown
### Run log

#### mlp_numpy.py — 2026-05-XX
- Epochs: 10
- Hidden size: 128
- Final test accuracy: 92.4%
- Notes: increasing hidden to 256 added 1% but 2x training time.
```

Also add:
- A screenshot of the terminal output for each script.
- The `loss.png` referenced in the README.
- A 3-sentence "What I learned" section for the week.

---

## Common gotchas

- MNIST data needs to download on first run. If your network is slow, do this on Day 4 morning.
- `numpy` softmax can overflow — subtract the max before exponentiating.
- `torch` MLP training without `model.train()` / `model.eval()` won't break MLPs (no dropout/batchnorm yet) but build the habit now.
- Keep batch size at 64 unless you have a reason to change it.

---

## What I learned (fill in by Day 7)

> ...

## What I'd do differently next time

> ...

## HireLn relevance

> The text classifier here is the smallest possible version of resume parsing. Week 2 replaces TF-IDF with embeddings and turns this into a real matching tool.
