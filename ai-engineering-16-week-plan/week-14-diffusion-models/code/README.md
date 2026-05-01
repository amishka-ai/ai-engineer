# Week 14 — Code

## What lives here

- `text2image_demo.py` — generate single image from a prompt.
- `controls_grid.py` — sweep seed × CFG × steps; save grid.
- `outputs/` — generated images (gitignored if too large).
- `report.md` — summarized observations + HireLn fit section.
- `diffusion-notes.md` — your own deep notes (link from week notes.md).

---

## Setup (Path A: local `diffusers`)

```bash
cd code
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

`requirements.txt`:
```
diffusers
transformers
accelerate
torch
Pillow
matplotlib
rich
python-dotenv
```

## Setup (Path B: hosted API)

Pick one of:
- Replicate (`replicate` Python client).
- Together AI.
- Vercel AI Gateway.

Add API key to `.env`.

---

## How to run

```bash
# Single image
python text2image_demo.py --prompt "minimalist hiring poster, blue and white, abstract" --seed 42

# Controls grid
python controls_grid.py \
    --prompt "minimalist hiring poster" \
    --seeds 1,2,3 \
    --cfg 3,7,12 \
    --steps 25
```

---

## Expected output

| Script | Expected |
|--------|----------|
| `text2image_demo.py` | One image saved to `outputs/`. |
| `controls_grid.py` | 9–12 images + composite grid saved. |

---

## How to document results

- Embed the grid in `report.md`.
- One bullet per control: what changed.
- HireLn fit / non-fit + ethical limits.

---

## HireLn relevance

Breadth, not depth. Sample uses (with caveats): branded outreach assets, anonymized avatars, synthetic test data.
