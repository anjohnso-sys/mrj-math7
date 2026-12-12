# Mr. J's Math 7 — Claude Code Project Guide

## Project overview
Static GitHub Pages site (`anjohnso-sys/mrj-math7`) of interactive HTML math tools for classroom use. All tools are self-contained single-file HTML/CSS/JS — no build step, no external dependencies, works offline once loaded. Sister site to `mrj-math8` (same conventions, same design system).

## Curriculum structure

| Unit | Title |
|------|-------|
| 1 | Positive and Negative Numbers |
| 2 | Fractions and Decimal Operations |
| 3 | Ratios, Rates and Percent |
| 4 | Functions |
| 5 | Linear Equations |
| 6 | Geometric Objects |
| 7 | Perfect Squares and Cubes |
| 8 | Circles and Volume |
| 9 | Sample Data |
| 10 | Probability |

These titles match the unit cards in `index.html`; keep the two in sync.

## File naming convention
```
unit{N}/Unit{N}_{ShortName}.html        ← general tool
unit{N}/Unit{N}_L{NN}_{ShortName}.html  ← lesson-specific tool
```
Examples: `unit1/Unit1_IntegerChips.html`, `unit1/Unit1_L01_FoldingNumberLine.html`

## Design system — tool pages (dark navy theme)

```css
/* Backgrounds */
body bg:        #1F3864
card/panel bg:  #142850
canvas bg:      #0f1a2e
border:         #2d4f8e

/* Text */
primary text:   #f1f5f9
muted text:     #94a3b8

/* Accents */
gold (heading, highlight): #F5A623
blue (positive):           #60a5fa
red (negative):            #f87171
purple:                    #a78bfa

/* Font */
'Segoe UI', system-ui, sans-serif
```

## Design system — index.html only

```css
page bg:        #f0f4fa   /* light, not dark */
header:         linear-gradient(135deg, #1a3a6b 0%, #2d6be4 100%)
card header:    #1a3a6b
unit badge:     #2d6be4
```

## Canvas conventions
- Standard size: 640×280 (horizontal tools), adjust as needed
- Rendering: `requestAnimationFrame` loop with `dt`-scaled movement
- Input: pointer events (touch-compatible), click-only from UI buttons (no drag from banks)
- Projector-friendly: large labels (≥17px), thick lines (lineWidth ≥ 4), high contrast

## Pedagogy constraints
- **Never display formulas or answers that give away the math** — tools support exploration, not shortcuts
- Tools should work without teacher explanation of the UI (intuitive affordances)
- Designed for classroom projector display — legibility over density

## Adding a new tool — checklist
1. Create `unit{N}/Unit{N}_{ShortName}.html`
2. Add a footer link back to the index, with the `.foot` styles used in existing tools:
   ```html
   <p class="foot"><a href="../index.html">&larr; Back to Mr. J's Math 7</a></p>
   ```
3. Open `index.html` and add a link inside the correct unit's `<ul class="resource-list">`:
   ```html
   <li><a href="unit{N}/FileName.html"><span class="icon">EMOJI</span> Title</a></li>
   ```
4. If the unit previously had only `<li><span class="coming-soon">Resources coming soon</span></li>`, remove that line.
5. Open a PR (see Publishing).

## Publishing — how this site gets updated
The GitHub repo is the source of truth. GitHub Pages serves the `main` branch (root folder),
so anything merged to `main` is live for students within a minute or two.

Claude publishes through pull requests:
1. Work on a `claude/...` branch, commit, push.
2. Open a PR into `main` describing what changed and what students will see.
3. Andrew reviews (open the changed page from the PR's branch if needed) and clicks **Merge**.
   Claude never pushes to `main` directly.

Practical rules:
- One PR per widget or per fix, so each can be reviewed and merged on its own.
- Renaming or moving a published file breaks any link Andrew has already shared with students
  (Google Classroom, slides). Ask before renaming; if it must move, keep the old path working.
- Never link a file from `index.html` that is not in the same PR or already on `main`.
- Andrew's local folder (`~/Documents/Claude/mrj-math7`) is an older working copy and can lag
  behind or run ahead of GitHub. Before editing a file, check whether the local copy differs
  from `main` and ask which one is current.
- Manual upload on github.com (*Add file → Upload files*) still works as a fallback. If used,
  drag the folder **contents**, never the `mrj-math7` folder itself, and remember uploads never delete.

At the end of every session, give Andrew the PR link(s) and say what is waiting on his merge.
