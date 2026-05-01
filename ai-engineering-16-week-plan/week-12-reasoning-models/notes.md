# Week 12 Notes — Reasoning Models

## Concept summary

> 5 sentences: what reasoning models change about how you build AI features.

...

---

## My explanation in simple words

### Reasoning model in one paragraph
A model trained to produce a thinking trace before its final answer. The thinking trace can be very long and improves performance on multi-step tasks. For the API consumer it looks like: send a prompt, get a (hidden or visible) thinking section + a final answer.

### CoT vs reasoning model
- CoT: prompt-engineered "let's think step by step". Works on regular models.
- Reasoning model: trained for it. Doesn't need (and often shouldn't have) explicit CoT prompting.

### When reasoning helps
- Multi-step math / logic / coding.
- Multi-criterion decisions (trade-off analysis).
- Long-horizon planning.

### When reasoning hurts
- Simple Q&A / lookup — overkill, slow, expensive.
- Creative writing / casual chat — overthinks.
- Latency-sensitive UX.
- Anything you'd benchmark by speed > quality.

### Cost / latency reality
- Reasoning models can use 10–100× the tokens.
- Latency can be 5–60s for a single answer.
- Plan for this in product design.

---

## Diagrams to draw

- [ ] CoT vs reasoning model anatomy.
- [ ] Test-time scaling curve.
- [ ] HireLn decision matrix: reasoning yes / no by feature.

---

## Key terms

| Term | One-line definition |
|------|---------------------|
| Reasoning model | Model trained to produce extended internal reasoning |
| Extended thinking | Anthropic's term for visible reasoning budget |
| o-series | OpenAI's reasoning model family |
| Test-time compute | Spending more inference compute for better answers |
| CoT | Chain-of-thought — prompt-engineered "think step by step" |
| Self-consistency | Sample multiple reasonings; majority vote |
| Tree of thoughts | Search over reasoning branches |
| Reasoning trace | The thinking text the model produces |

---

## Confusing points

- [ ] Should I expose the reasoning trace to recruiters?
- [ ] How do you cap thinking budget?
- [ ] When does ensembling beat a single reasoning call?

---

## How this applies to HireLn

- Final hiring recommendation = ideal reasoning model fit.
- Resume parsing = stay on cheap, fast models.
- Use the trace as part of the audit log — but don't show raw to recruiters; summarize.

---

## Interview-style questions

1. What changes between CoT and a true reasoning model?
2. Walk me through when you'd pick Sonnet vs Opus vs an o-series model.
3. How do you measure ROI of reasoning in production?
4. Where does reasoning's failure mode hide?
5. What's the role of self-consistency?
6. Is the reasoning trace trustworthy?

---

## End-of-week reflection

**What clicked:** ...
**Still fuzzy:** ...
**Score 1–5:** ___
