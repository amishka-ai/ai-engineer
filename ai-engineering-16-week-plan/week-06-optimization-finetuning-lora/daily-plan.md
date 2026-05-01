# Week 6 — Daily Plan (2 hours/day)

## Day 1 — Inference optimizations
- **Concept (20):** Watch a short KV cache explainer.
- **Reading (35):** AI Engineering Ch. 7 — inference section.
- **Build (55):** (Optional) add a naive KV cache to your week-4 mini-GPT. Otherwise: re-watch attention block.
- **Reflection (10):** Why does KV caching change the math of cost?

## Day 2 — Quantization & LoRA paper
- **Concept (20):** Watch a 10-min "what is quantization" video.
- **Reading (35):** Skim LoRA paper (sections 1–3) + AI Engineering Ch. 7 fine-tuning section.
- **Build (55):** Sketch LoRA matrix decomposition. Pick which task you'll fine-tune for.
- **Reflection (10):** Why doesn't a small rank break the model?

## Day 3 — Dataset prep
- **Concept (20):** Read HF `trl.SFTTrainer` quickstart.
- **Reading (35):** "Dataset prep best practices" any one blog.
- **Build (55):** Write `instruction_dataset.jsonl` (100+ examples). Validate.
- **Reflection (10):** What's missing from your dataset?

## Day 4 — Baseline + setup
- **Concept (20):** Skim `peft` library README.
- **Reading (35):** AI Engineering Ch. 7 — fine-tuning practicalities.
- **Build (55):** Run your week-5 eval harness against the base model. Record numbers.
- **Reflection (10):** What's the gap you're hoping to close?

## Day 5 — Fine-tune
- **Concept (20):** Read QLoRA paper intro.
- **Reading (35):** HF `peft` LoRA config docs.
- **Build (55):** Run `train.py` (SFT + LoRA). Watch loss curve.
- **Reflection (10):** Did loss decrease? By how much?

## Day 6 — Evaluate + decide
- **Concept (20):** Skim "fine-tune vs prompt" blog (any).
- **Reading (35):** AI Engineering Ch. 7 — when to fine-tune.
- **Build (55):** Run eval on the fine-tuned model. Build comparison table.
- **Reflection (10):** Will you ship it? Justify.

## Day 7 — Review & portfolio
- **Concept (20):** Self-test reflection questions.
- **Reading (35):** Skim Hands-On Ch. 8 (preview week 7 RAG).
- **Build (55):** Tag `week-06-done`. Push. Update tracker.
- **Reflection (10):** LinkedIn post — focus on the decision.
