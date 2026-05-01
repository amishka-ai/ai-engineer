# Week 12 Build Task — Hiring Recommendation Engine + Reasoning vs Non-Reasoning Comparison

## Problem statement

Build a HireLn hiring recommendation prompt that takes a candidate dossier (resume, JD, interview answers) and produces a structured recommendation. Run it through three model conditions and compare quality, cost, and latency.

---

## Inputs

- 10 synthetic "candidate dossiers": each is `{resume, jd, interview_qa[]}`.
- Three model conditions:
  1. Reasoning model (Claude with extended thinking, or `o4-mini`/`o3` variant).
  2. Non-reasoning, no CoT (e.g., `claude-haiku-4-5`, `gpt-4o-mini`).
  3. Non-reasoning + CoT prompt (same model as #2 but "think step by step").

---

## Outputs

- Structured recommendation per case:
  - `recommendation`: `hire` | `another_round` | `no_hire`.
  - `top_strengths`: list.
  - `top_risks`: list.
  - `evidence_quotes`: list of strings tying claims to the dossier.
  - `confidence`: 1–5.
- Comparison report: judged quality (your week-11 judge), cost, latency.

---

## Tech stack suggestion

- `anthropic` SDK (extended thinking) or `openai` SDK (o-series).
- Reuse week-11 judge.
- `pydantic` for the recommendation schema.

---

## Step-by-step implementation plan

### Day 1 — Reasoning models reading
- AI Engineering Ch. 5.
- Anthropic extended thinking docs.
- OpenAI o-series docs.

### Day 2 — Build dossier dataset
- 10 cases with diverse outcomes (clear hire, clear no-hire, ambiguous).

### Day 3 — Recommendation prompt + schema
- Pydantic schema.
- Prompt asks for evidence quotes — discourages hallucination.

### Day 4 — Run condition 1 (reasoning)
- Anthropic with extended thinking.
- Save outputs + token usage + latency.

### Day 5 — Run conditions 2 + 3 (non-reasoning, with/without CoT)
- Same prompt, two models.
- Save outputs + tokens + latency.

### Day 6 — Judge + compare
- Use week-11 judge with a hiring-decision rubric.
- Build comparison table: quality, cost per call, latency.

### Day 7 — Reflect & ship
- Tag `week-12-done`. Update tracker. LinkedIn post.

---

## Acceptance criteria

- [ ] 10 dossiers committed.
- [ ] All 3 conditions run end-to-end.
- [ ] Judge scores all outputs.
- [ ] Comparison table: quality / cost / latency.
- [ ] Decision doc: "for HireLn, I'd use X for surface A and Y for surface B because...".

---

## Stretch goals

- Add a self-consistency variant: 5 samples + majority vote on a non-reasoning model.
- Test "reasoning summary only" — collapse trace into a 50-word recap before presenting.
- Try DeepSeek R1 (free / cheap) as a 4th condition.
- Wire recommendation engine into your week-9/10 agent as a tool.

---

## How to make it portfolio-ready

- Comparison table prominent in the README.
- One example showing the full reasoning trace + final structured output.
- Honest discussion of cost vs quality.
- HireLn relevance: when reasoning is worth the wait.
