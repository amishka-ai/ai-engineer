# Week 15 — Code (HireLn Capstone)

## Layout

```
hireln-capstone/
  parse/                 # week 5/6 schemas
    resume.py
    jd.py
  match/                 # week 2 + 7/8 retrieval
    embed.py
    rank.py
  qa/                    # week 7/8 RAG
    pipeline.py
  agent/                 # week 9/10 agent + memory + MCP
    runtime.py
  recommend/             # week 12 reasoning recommendation
    engine.py
  judge/                 # week 11 LLM judge
    score.py
  data/
    resumes/
    jds/
  audit_log/
  app.py                 # CLI or Streamlit entrypoint
  architecture.md
  demo.md
  requirements.txt
```

---

## Setup

```bash
cd code/hireln-capstone
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env  # ANTHROPIC_API_KEY, etc.
```

---

## How to run

### CLI mode

```bash
# Ingest sample data
python app.py ingest --data data/

# Match candidates
python app.py match --jd "Senior Backend Engineer"

# Q&A about a candidate
python app.py ask --candidate alice --question "Has Alice led teams?"

# Hiring recommendation (eval-gated)
python app.py recommend --candidate alice --jd "Senior Backend Engineer"
```

### Streamlit mode (optional)

```bash
streamlit run app.py
```

---

## Expected output

| Command | Expected |
|---------|----------|
| `ingest` | Resumes + JDs parsed + indexed. |
| `match` | Top-K candidates with similarity scores. |
| `ask` | Grounded answer with citations. |
| `recommend` | Structured recommendation, eval-gated. If gated out: "Needs human review" + concerns. |

---

## How to document results

`demo.md` contains 3 end-to-end scenarios:
1. Clear hire.
2. Clear no-hire.
3. Ambiguous case → judge gates output.

Plus screenshots / terminal recordings + cost/latency notes.

---

## HireLn relevance

This **is** HireLn AI v0. Centerpiece of the portfolio. Week 16 hardens it.
