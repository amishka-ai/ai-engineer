# Study Rhythm — Daily & Weekly Cadence

The single most important file in this repo. If you only follow this rhythm and ignore everything else, you will still finish.

---

## Daily 2-hour structure

Same structure every day. No improvisation. The structure is what makes 16 weeks feasible.

| Block | Duration | What you actually do |
|-------|----------|----------------------|
| **1. Concept understanding** | 20 min | Watch one short video, re-read a 2–3 page section, or sketch the day's idea on paper. Goal: be able to *say* the idea in one sentence. |
| **2. Reading** | 35 min | One focused chunk from the week's primary book/resource. Highlight + margin-note. No skimming. |
| **3. Build / code** | 55 min | Open `code/`. Implement, run, debug. Goal: at least one runnable thing committed by end of block. |
| **4. Notes + reflection** | 10 min | Update `notes.md`. Log: what I learned, what confused me, one HireLn application idea. |

### Rules
- ⏰ Same time slot every day. Calendar block it.
- 📵 Phone in another room.
- 🧪 If a block runs long, steal from reading — never from build.
- 🪵 Always finish with the 10-minute note. The note is the proof.

---

## Weekly rhythm (Day 1 → Day 7)

Every week follows the same arc. The week folder's `daily-plan.md` will have the topic-specific version. This is the meta-pattern.

| Day | Focus | Output |
|-----|-------|--------|
| **Day 1 — Understand** | Get the high-level shape of the concept. Watch overview videos, sketch diagrams. Don't code. | 1 page of hand-drawn diagrams in `notes.md` |
| **Day 2 — Read** | Deep read of the primary book chapter / resource. Take structured notes. | Full notes section in `notes.md` |
| **Day 3 — First implementation** | Get something running. Ugly is fine. Print statements everywhere. | First commit in `code/` |
| **Day 4 — Improve** | Refactor, add edge cases, handle errors, add tests. | Cleaner commit, README in `code/` updated |
| **Day 5 — Apply to HireLn** | Use the week's artifact on a real HireLn input (resume, JD, candidate answer). | A demo run logged in `notes.md` |
| **Day 6 — Debug + document** | Fix what you missed. Write a clear `code/README.md` so a stranger could re-run it. | Polished `code/README.md` |
| **Day 7 — Review + portfolio note** | Write the week's LinkedIn-ready paragraph. Update `portfolio-tracker.md`. Tag the commit. | LinkedIn post draft + tracker row updated |

---

## Time discipline

- **2 hours, hard cap.** If you go over, stop. Tomorrow exists.
- **Pause days are allowed (1/week).** Move them, never delete them. 7-day weeks finish in 16 calendar weeks.
- **If you miss a day**, do *not* "double up" the next day. Compounding fatigue ruins the build hour. Drop one of the future apply/debug days instead.

---

## What "done" looks like each day

Daily definition of done (DoD):

- [ ] Concept block: I can explain today's idea in one paragraph, out loud.
- [ ] Reading block: my notes contain at least 3 specific quotes or ideas from the source.
- [ ] Build block: something new ran. Commit hash exists.
- [ ] Reflection block: `notes.md` updated with date, what worked, what didn't.

If any of these is missing, the day didn't happen. Don't lie to the tracker.

---

## Tooling

- **Editor:** VS Code or Cursor (Cursor recommended; you'll be working with AI a lot).
- **Notebooks:** Jupyter for exploration, `.py` files for anything you'd rerun.
- **Version control:** Git, commit at end of every build block. Push end of every day.
- **Note format:** Markdown only. No PDFs, no Notion lock-in. Your notes must be greppable.
- **Environment:** Python 3.11+, `uv` or `poetry` for deps, `.venv` per week folder if needed.

---

## Weekly review checklist (every Sunday)

- [ ] Update `portfolio-tracker.md` row for this week.
- [ ] Write 100–150 word LinkedIn draft in `notes.md`.
- [ ] Tag the week's final commit: `git tag week-XX-done`.
- [ ] Open next week's `README.md` and skim the build task.
- [ ] Pre-load next week's reading on Kindle/iPad.

---

## When motivation drops (it will)

- Re-read the HireLn map. Remember why you're doing this.
- Drop the reading block to 15 min, keep the build block. Building survives motivation crashes; reading doesn't.
- Ship something tiny. A 10-line script committed beats a 200-page reading session you don't remember.
