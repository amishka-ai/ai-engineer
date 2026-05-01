# Week 1 Notes — Neural Networks & Learning Basics

> Fill in as you study. Date each entry. Keep this file small and high-signal.

---

## Concept summary (after reading)

> Write a 5-sentence summary of "what a neural network is and how it learns." No jargon. As if explaining to a smart friend who codes but doesn't know ML.

...

---

## My explanation in simple words

### What is a neural network?
...

### What is gradient descent (in one paragraph)?
...

### What is backpropagation (in one paragraph)?
...

### What is the difference between supervised, self-supervised, contrastive, and reinforcement learning?
| Paradigm | Where the labels come from | Example | LLM connection |
|----------|----------------------------|---------|----------------|
| Supervised | Humans label data | Spam classifier | Fine-tuning |
| Self-supervised | Data labels itself (next token) | Predicting the next word | Pretraining |
| Contrastive | Pairs are pulled together / pushed apart | CLIP image-text pairs | Embedding training |
| Reinforcement | Reward signal | Game playing, RLHF | Post-training (RLHF/DPO) |

### What are scaling laws and why do they matter?
...

---

## Important diagrams to draw (do these by hand)

- [ ] A single neuron: inputs → weights → bias → activation → output
- [ ] Forward pass through a 2-layer MLP
- [ ] The backprop chain rule (gradients flowing right-to-left)
- [ ] Loss landscape with gradient descent path
- [ ] Self-supervised learning loop (next-token prediction)

Photograph and paste links here:
- [ ] Diagram 1: ...
- [ ] Diagram 2: ...

---

## Key terms (quick reference)

| Term | One-line definition |
|------|---------------------|
| Parameter | A number the model learns (weights + biases) |
| Weight | Coefficient on an input |
| Bias | Constant added to a weighted sum |
| Activation function | Non-linearity applied after the linear step |
| Loss function | A scalar measuring how wrong the model is |
| Gradient | Partial derivative of loss w.r.t. a parameter |
| Learning rate | How big a step to take in the direction of the gradient |
| Epoch | One full pass through the training set |
| Batch | A subset of the data used for one gradient step |
| Overfitting | Model learns training data noise, fails on new data |
| Self-supervised | Labels are derived from the data itself |
| Contrastive | Loss function that pulls similar pairs together |
| RLHF | Reinforcement Learning from Human Feedback |
| Scaling law | Empirical relationship between data, params, compute, and quality |

---

## Confusing points (revisit this section daily)

- [ ] ...
- [ ] ...

---

## How this applies to HireLn

- When HireLn trains a custom resume parser later (week 6), it will use **supervised** learning on labeled resume fields.
- When HireLn embeds resumes for matching (week 2 onward), the underlying embedding model was trained with **contrastive / self-supervised** objectives.
- When HireLn improves an interview-question generator using human ratings, that's **RLHF/DPO** (week 5/6 territory).
- Scaling laws inform whether HireLn should call a 7B model vs a 70B model — accuracy/cost tradeoff.

---

## Interview-style questions (test yourself end of week)

1. Why is non-linearity essential? What happens without it?
2. Walk me through one step of backprop in a 2-layer MLP.
3. Why is cross-entropy preferred over MSE for classification?
4. What's the difference between SGD and Adam?
5. Define self-supervised learning vs unsupervised learning.
6. Why did Chinchilla rebalance how we think about scaling?
7. What's the bias term actually doing geometrically?
8. Why do bigger learning rates not always train faster?
9. Explain RLHF in two sentences.
10. Why might a model be overfitting even with high training accuracy?

> Answer each in writing. Compare to your Day 7 self.

---

## End-of-week reflection

**What clicked this week?**
...

**What's still hand-wavy?**
...

**What was the most surprising thing?**
...

**Score 1–5:** ___
