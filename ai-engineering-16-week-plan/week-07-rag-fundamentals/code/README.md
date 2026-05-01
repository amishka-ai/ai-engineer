# Week 7 — Code

## What lives here

- `chunkers.py` — fixed-size + recursive chunkers; `chunk_compare.py` shows the difference.
- `ingest.py` — ingest resumes & JDs into local Chroma.
- `retrieve.py` — query → top-k chunks with metadata filters.
- `ask.py` — full RAG: query → retrieve → prompt → answer + citations.
- `demo.md` — 5 Q&A pairs with screenshots/output.
- `chroma_db/` — local persistence (gitignored or committed if small).
- `data/` — symlink or copy of `data/hireln-samples/` from week 2.

---

## Setup

```bash
cd code
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

cp .env.example .env  # ANTHROPIC_API_KEY or OPENAI_API_KEY
```

`requirements.txt`:
```
chromadb
sentence-transformers
anthropic
openai
pypdf
langchain-text-splitters
python-dotenv
rich
```

---

## How to run

```bash
# 1. Ingest
python ingest.py --data data/

# 2. Retrieve only (debug)
python retrieve.py --query "Python FastAPI experience" --candidate alice --top-k 5

# 3. Full Q&A
python ask.py --candidate alice --question "Has Alice led a team of 5+ people?"

# 4. Q&A about a JD
python ask.py --jd "Senior Backend Engineer" --question "What are the must-have skills?"
```

---

## Expected output

| Script | Expected |
|--------|----------|
| `ingest.py` | Logs N chunks added per file. Final count printed. |
| `retrieve.py` | Top-k chunks with similarity scores and metadata. |
| `ask.py` | Grounded answer + cited chunk IDs. Refuses if answer not in context. |

---

## How to document results

- Embed terminal screenshots in `demo.md`.
- Show one **expected refusal** (question not answerable from context).
- Note latencies for embed / search / LLM.
- Add a "future improvements" section linking to Week 8 (rerank, query rewrite, guardrails).

---

## HireLn relevance

This is **HireLn Resume/JD Q&A v1**. Recruiters can ask questions and get cited answers. Week 8 hardens this for production.
