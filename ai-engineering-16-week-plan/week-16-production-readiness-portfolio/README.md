# Week 16 — Production Readiness & Portfolio

## Learning objective

By end of week, your capstone is GitHub-ready, monitored, cost-bounded, and documented for both technical and non-technical audiences. You have a portfolio narrative that turns 16 weeks of effort into a credible AI-engineer story.

---

## Concepts to understand

- Reliability: graceful failures, retries, timeouts, circuit breakers
- Monitoring: latency, error rate, cost per call, eval drift
- Observability: structured logging, traces, dashboards
- Cost optimization: model tiering, caching, batching, smaller models, prompt caching
- Evaluation pipeline: golden + production sampling
- Product thinking: pricing, value, customer truth
- Portfolio writing: README, architecture diagram, narrative, story

---

## Concept → Resource → Build

| Concept | Resource | Build action |
|---------|----------|--------------|
| Reliability | DMLS Ch. 7 | Add retries + timeouts + graceful degradation |
| Monitoring | DMLS Ch. 8; AI Engineering Ch. 9 | Wire structured logs + a tiny dashboard |
| Cost optimization | AI Engineering Ch. 9–10 | Add prompt caching, model tier routing |
| Eval pipeline | AI Engineering Ch. 4 | Schedule eval runs (CI / cron) |
| Portfolio writing | "How to write a great README" guides | Final README + architecture diagram |
| LinkedIn narrative | Your own past 15 LinkedIn drafts | Write the wrap-up post |

---

## Daily 2-hour schedule

See [`daily-plan.md`](./daily-plan.md).

---

## Weekly deliverable

A capstone repo that:
- Has a polished README (intro + flows + arch + costs + roadmap).
- Has structured logging + a tiny dashboard or CSV-driven plot.
- Has prompt caching enabled where supported.
- Has model-tier routing (cheap fast model for parsing/matching; reasoning model for recommendations).
- Has a CI workflow (or local script) running the week-11 evals.
- Has an architecture diagram (PNG / SVG embedded in README).
- Has a final LinkedIn post drafted: the 16-week journey.

---

## HireLn application

This is **HireLn AI shipped, monitored, and trustworthy**. From here, you can demo to recruiters, customers, or potential hires; or use as the credential for your AI-engineering pivot.

---

## Definition of done

- [ ] README polished, beginner-readable, shows the system off.
- [ ] Architecture diagram embedded.
- [ ] Eval pipeline runs on demand (and ideally CI).
- [ ] Cost-per-decision logged.
- [ ] Model tiering live: cheap models on cheap surfaces, reasoning where it matters.
- [ ] Audit log retained.
- [ ] Final LinkedIn post + roadmap committed.
- [ ] `portfolio-tracker.md` fully filled in.

---

## Common mistakes to avoid

- ❌ Polishing the wrong things — the README is more leverage than the code.
- ❌ Adding new features. This is finishing week, not building week.
- ❌ Skipping the diagram. It's the most-shared piece of the portfolio.
- ❌ Forgetting cost narrative. Recruiters/buyers care.
- ❌ Burying the LinkedIn post — make it the last commit.

---

## Portfolio artifact this week

- **GitHub-ready artifact:** Capstone repo at `v1.0` — polished README with embedded architecture diagram, retries/timeouts/fallback in place, structured logs + tiny dashboard, prompt caching enabled, model-tier routing, one-command eval pipeline, and `next-steps.md` roadmap.
- **LinkedIn post hook (wrap-up, ≤ 250 words):** *"16 weeks. 224 hours. One AI engineering portfolio. Here's what I built, what I'd redo, and what's next."* — link the capstone repo and the 16 prior weekly posts.
- **Demo evidence to capture:** README hero screenshot + dashboard screenshot + cost/latency table + the `v1.0` git tag + the final wrap-up post.
- **Builds on:** Week 15 capstone.
- **Feeds into:** Your career.

---

## Reflection questions

1. What's the system's weakest production link?
2. What's the cost per recommendation today? Acceptable?
3. What part of this is most defensible long-term?
4. What's the next 3-month roadmap?
5. If you had to pitch HireLn AI in 30 seconds — what's the line?
6. What did 16 weeks change about how you think about AI?
