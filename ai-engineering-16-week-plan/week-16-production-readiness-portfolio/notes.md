# Week 16 Notes — Production Readiness

## Concept summary

> 5 sentences: what makes an AI system production-ready vs demo-ready.

...

---

## My explanation in simple words

### Reliability checklist
- Timeouts on every external call.
- Retries with backoff for transient errors.
- Graceful degradation when reasoning model fails (fallback to faster model).
- Circuit breakers when error rate spikes.

### Observability
- Structured logs: per-call, JSON, fields = `feature, model, latency, tokens, cost, judge_score, decision`.
- Aggregate dashboards: P50/P95 latency, $/decision, eval drift over time.
- Sampling: keep ~5% of production calls for offline eval refresh.

### Cost optimization (in order of bang-for-buck)
1. Use a smaller model where possible (Haiku/Mini for high-volume).
2. Prompt caching for stable system prompts.
3. Cache retrieval results when query is unchanged.
4. Batch similar requests if API supports it.
5. Cap reasoning budgets.
6. Use fewer few-shot examples.

### Portfolio narrative
- Lead with the **artifact**, not the process.
- Then story arc: 16 weeks, what each week added, the integration.
- Architecture diagram is the hero image.
- Cost / latency table = "I think like an engineer, not a hobbyist."

---

## Diagrams to draw

- [ ] Final architecture (clean, color-coded by tier).
- [ ] Cost flow per decision.
- [ ] Eval pipeline (golden + production sample).
- [ ] Failure-mode tree.

---

## Key terms

| Term | One-line definition |
|------|---------------------|
| SLO | Service-level objective (e.g., 95% < 5s) |
| Eval drift | Production performance moving away from golden set |
| Prompt caching | Reusing static prompt prefixes to save tokens |
| Model tiering | Routing to cheaper/smarter models per task |
| Circuit breaker | Stop calling failing service after threshold |
| Audit log | Per-decision record for compliance |

---

## Confusing points

- [ ] How often to refresh golden set?
- [ ] When to fail-open vs fail-closed?

---

## How this applies to HireLn

This week is HireLn going from "demo on a laptop" to "could be shown to a customer." Trust + compliance + cost = product readiness.

---

## Interview-style questions

1. Walk me through your monitoring strategy.
2. What's your cost / decision today? What would you do to halve it?
3. Where's the system most likely to fail?
4. How do you keep evals from going stale?
5. What's the SLO target you'd set?
6. What's the next 3-month roadmap?

---

## End-of-week reflection

**16 weeks done. What changed in me?**
...

**Score this entire journey 1–5:** ___

**Most valuable single week:** ...

**Most overrated week:** ...
