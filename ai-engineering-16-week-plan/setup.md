# Day-0 Setup

Do this **before Week 1, Day 1**. ~90 minutes total. Removes every "I can't start because..." excuse.

---

## 1. Accounts (free tiers are enough for most weeks)

| Service | Why | When you'll first use it | Free? |
|---------|-----|--------------------------|-------|
| **Anthropic API** ([console.anthropic.com](https://console.anthropic.com)) | Claude (default for most weeks) | Week 5 | $5 free credit |
| **OpenAI API** | GPT for comparisons; o-series in Week 12 | Week 5 | Pay-as-you-go |
| **Hugging Face** ([huggingface.co](https://huggingface.co)) | Models, datasets, `tokenizers` lib | Week 2 | Free |
| **Google Colab** ([colab.research.google.com](https://colab.research.google.com)) | Free T4 GPU for Week 6 LoRA fine-tune | Week 6 | Free |
| **GitHub** | Push every week's repo | Week 1 onward | Free |
| **LinkedIn** | Weekly portfolio post | Every Sunday | Free |

> **Budget tip:** Set a monthly spend cap on each API console (Anthropic: $20, OpenAI: $20). If you hit it, slow down rather than overspend.

---

## 2. Local environment

### Required
- **Python 3.11+** (`python3 --version`).
- **Git** (`git --version`).
- **VS Code** or **Cursor** (Cursor recommended — you'll be working alongside AI a lot).
- A package manager: `uv` (fastest), `poetry`, or plain `pip`.

### Mac-specific
```bash
# If you don't have homebrew yet
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

brew install python@3.11 git
# Optional but worth it:
brew install uv
```

### Sanity-check installs
```bash
python3 --version          # 3.11+
git --version              # any recent
uv --version               # if you installed it
```

---

## 3. Hardware reality check

| Week | Hardware needed |
|------|-----------------|
| 1–5 | Any laptop. CPU only. |
| 6 (LoRA fine-tune) | **Use Colab T4 (free).** Local CPU works for tinier models but is painfully slow. |
| 7–12 | API-based — any laptop is fine. |
| 13 (CLIP) | Mac M-series fine. Discrete GPU = faster. |
| 14 (diffusion) | Either GPU/Mac M-series for `diffusers`, **or** use a hosted API (Replicate/Together/Stability). |
| 15–16 | Any laptop. |

> **TL;DR:** Get going with whatever you have. Decide on Colab vs hosted API on Day 1 of Weeks 6 and 14.

---

## 4. Sample data folder (used by Weeks 2–15)

Create this once. Reused across nearly every week. Keep it out of version control if the data is sensitive (synthetic only — never real candidate data).

```bash
cd "/Users/amish/Documents/AI Engineer/ai-engineering-16-week-plan"
mkdir -p data/hireln-samples/{resumes,jds,interview_qa,portfolio_images}
```

### What to put in each folder

| Folder | Contents | Count | Format |
|--------|----------|-------|--------|
| `resumes/` | Synthetic resumes covering varying seniority, roles, formats | 5+ | `.txt` (start) or `.pdf` (later) |
| `jds/` | Synthetic job descriptions across the same role spectrum | 5+ | `.txt` |
| `interview_qa/` | One file per role: question + good answer + bad answer | 4+ | `.json` |
| `portfolio_images/` | Public-domain images (Unsplash / generated): UIs, dashboards, whiteboards, architecture diagrams | 8–12 | `.jpg` or `.png` |

### How to generate the synthetic data

Easiest path: ask Claude/GPT to generate the synthetic resumes/JDs for you on Day 1 of Week 2. Verify the data looks plausible. **Never use real candidates' resumes.**

---

## 5. Repo + git basics

```bash
cd "/Users/amish/Documents/AI Engineer/ai-engineering-16-week-plan"

git init
git add .
git commit -m "Init: 16-week AI engineering plan"

# Optional: create a private GitHub repo
gh repo create ai-engineering-16-week-plan --private --source=. --remote=origin --push
```

### Tagging convention (use every week)

```bash
git tag week-01-done
git push --tags
```

This creates a clear timeline and makes the LinkedIn post / portfolio narrative easy at week 16.

---

## 6. Per-week env policy

Each week's `code/` folder gets its own `.venv`. Avoids dependency conflicts across weeks (e.g., `chromadb` and `diffusers` don't always play nice).

```bash
cd week-XX-.../code
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

---

## 7. Secrets

Never commit API keys. Each week's `code/` folder should have:

`.env.example` (committed):
```
ANTHROPIC_API_KEY=
OPENAI_API_KEY=
HUGGINGFACE_TOKEN=
```

`.env` (gitignored): your actual keys.

Add to top-level `.gitignore`:
```
.env
.venv/
__pycache__/
*.pyc
chroma_db/
checkpoints/
adapters/
runs/
audit_log/
outputs/
```

---

## 8. Cost discipline

| Tactic | Where it matters |
|--------|------------------|
| Use Anthropic prompt caching | Week 5+ (system prompt doesn't change between runs) |
| Tier models — Haiku for parsing, Sonnet for QA, Opus for recommendations | Week 12+ |
| Cache embeddings on disk | Week 2 onward |
| Cap reasoning thinking budget | Week 12 |
| Batch eval runs | Week 5, 11 |

Track $/week in `portfolio-tracker.md`. If a week costs > $10, investigate before continuing.

---

## 9. Day-0 checklist

- [ ] Anthropic key obtained.
- [ ] OpenAI key obtained (or decided to skip until Week 12).
- [ ] HF account created.
- [ ] Colab tested (run any 1-line notebook).
- [ ] Python 3.11+ installed locally.
- [ ] Repo initialized + first commit + (optional) pushed to private GitHub.
- [ ] `data/hireln-samples/` folder created (data itself can wait until Week 2).
- [ ] `.env.example` template ready.
- [ ] Calendar block: 2 hours/day, same time, for 16 weeks.

When this checklist is green, open [`week-01-neural-networks/daily-plan.md`](./week-01-neural-networks/daily-plan.md) and start Day 1.
