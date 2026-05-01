# Week 16 Build Task — Productionize Capstone + Portfolio

## Problem statement

Take the week-15 capstone and harden it for production-ish use: reliability, observability, cost, and a shareable portfolio narrative.

---

## Inputs

- The week-15 capstone repo as-is.
- All 15 LinkedIn drafts from prior weeks.
- Portfolio tracker.

---

## Outputs

- A `README.md` for the capstone that a recruiter or hiring manager can read in 5 minutes.
- An architecture diagram (PNG or SVG) embedded in the README.
- Reliability layer: retries, timeouts, graceful fallback.
- Observability layer: structured logging + a tiny dashboard (Streamlit/HTML/CSV plots).
- Cost layer: model tiering + prompt caching where supported.
- Eval pipeline that runs on demand (script + optional GitHub Action).
- Final LinkedIn wrap-up post (≤ 250 words).
- Roadmap doc: `next-steps.md`.

---

## Tech stack suggestion

- `tenacity` for retries.
- `structlog` or stdlib `logging` for structured logs.
- Anthropic prompt caching (or OpenAI equivalents).
- GitHub Actions (optional) for CI eval.
- Excalidraw / Mermaid / draw.io for the diagram.

---

## Step-by-step implementation plan

### Day 1 — Reliability
- Add `tenacity` retries to all LLM calls.
- Add timeouts.
- Add fallback: if reasoning model fails, downgrade to non-reasoning + add a flag to recommendation.

### Day 2 — Observability
- Wrap each call with a structured log line.
- Build a tiny `dashboard.py` (Streamlit or matplotlib) that reads logs and shows P50/P95 latency, $/decision, judge-score distribution.

### Day 3 — Cost
- Enable prompt caching for stable system prompts.
- Audit per-call cost; document.
- Move parsing/matching to a cheaper model tier.
- Cap reasoning thinking budget.

### Day 4 — Eval pipeline
- One-command script that runs week-11 judge against the capstone's outputs on the golden set.
- Optional: GitHub Action that runs eval on PR.

### Day 5 — Architecture diagram + README
- Build the diagram (Excalidraw / Mermaid).
- Rewrite the capstone's README:
  - Hero: what it does in 1 paragraph + diagram.
  - Flows.
  - Architecture.
  - Costs.
  - Roadmap.
  - Author / journey context.

### Day 6 — Final LinkedIn + roadmap
- Wrap-up post drafted.
- `next-steps.md` listing the 5 things you'd build next.
- Tag the repo `v1.0`.

### Day 7 — Reflect & celebrate
- Update `portfolio-tracker.md` fully.
- Push everything.
- Post LinkedIn.
- Write a 1-page personal retrospective.

---

## Acceptance criteria

- [ ] Capstone README is recruiter-readable.
- [ ] Architecture diagram embedded.
- [ ] Retries + timeouts + fallback in place.
- [ ] Structured logs + tiny dashboard.
- [ ] Cost numbers documented.
- [ ] Model tiering active.
- [ ] Eval pipeline runs from one command.
- [ ] Final LinkedIn post drafted.
- [ ] `next-steps.md` written.
- [ ] All weeks marked Shipped/Polished in tracker.

---

## Stretch goals

- Deploy capstone to a live URL (Vercel / Render / Fly).
- Open-source the repo with MIT license.
- Record a 3-minute Loom demo embedded in the README.
- Write one in-depth blog post on the most interesting week.

---

## How to make it portfolio-ready

This **is** the portfolio week. The README + diagram + LinkedIn post is the product. Spend most time there.
