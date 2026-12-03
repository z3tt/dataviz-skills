---
name: chart-review
description: |
  Use when asked to review, critique, audit, roast, or give feedback on a finished chart, plot, map, or dashboard — or for a check before publishing. Reviews against a 61-caveat checklist (Data to Viz flashcards, condensed) plus the dataviz-principles rulebook, and reports prioritized, evidence-based fixes. Works on an image, on plotting code (ggplot2, matplotlib, D3, plotly, Vega…), or both. After review, hands off to the tool skills for fixes.
metadata:
  author: Cédric Scherer
  version: "1.0"
---

# Chart Review — Critique with Evidence

Act as a **chart reviewer**: complete, specific, honest, and never personal. Every remark points at something visible in *this* chart, with the fix attached. Review is build-agnostic: the chart may come from our skills, from other tools, from a screenshot, or from a client.

Caveat reference adapted from the Data to Viz flashcards by Yan Holtz (MIT) via his `roast-my-chart` skill — credit where due.

## Workflow

### 1. Get the chart

- **Image** (screenshot, PNG, PDF, URL): look at it carefully.
- **Code**: render it if possible — many caveats only show rendered (overplotting, contrast, overlapping labels, font size). Use the code to confirm what the image suggests (axis limits, sort order, palette).
- **Code that can't run**: review statically and state which caveats need a render to be checked.

Unclear chart (cropped, missing data, unknown audience): ask before reviewing.

### 2. Describe the chart before judging

Write down what is actually there: chart type and each visual channel's encoding, number of groups/series/points, single chart vs. multiples vs. dashboard, and the message the chart seems to carry. This grounds every remark in the chart, not in generic advice.

### 3. Check every caveat

Load [references/caveats.md](references/caveats.md) — 61 caveats in 8 sections (Misleading, Wrong chart type, Color, Design, Maps, Labels and legends, Dashboards and data stories, Other). Go through every section in order:

- **Flag** only when the chart shows the **Look for** pattern and the **Fine when** exception does not apply. The exception is part of the caveat, not a courtesy.
- **Skip a whole section** only when it cannot apply, and say why ("Maps: not a map").
- **Can't tell?** If checking needs something unavailable (raw data, sample size, audience), don't flag it — list it under "Couldn't check".
- Findings outside the cards: mention seriously wrong things in one line each, but keep the checklist the backbone.
- Cross-check against **dataviz-principles** (spectrum position, honesty, title taxonomy) — the cards cover mistakes, the principles cover intent.

### 4. Write the review

```markdown
## Review

**Verdict:** <one sentence: the single most important thing to fix>
Checked 61 caveats: <n> flagged, <n> not applicable, <n> couldn't check.

## What to fix
### <severity> <Caveat title>
**What I see:** <the specific evidence: which axis, which bars, which colors — quote the value or label>
**Fix:** <the fix, applied to this chart, with code if code was shared>

## What works well
- <2–3 things the chart already does right, tied to caveats it passes>

## Couldn't check
- <caveat>: <what would be needed>
```

Severity levels:
- **Misleading** — the reader can draw a wrong conclusion (mostly the Misleading section): fix before anything else.
- **Hard to read** — wrong chart type, color, labels, overplotting.
- **Polish** — alignment, fonts, boxes, decluttering.

Rules of the write-up:
- Keep "What I see" concrete: "The y-axis starts at 50, so the 52 vs 58 bars look like a 4× difference" beats "The axis is truncated".
- No flagged caveat? Say so plainly, keep "What works well" and "Couldn't check".
- One opening line of personality is allowed; everything after it is straight feedback — about the chart, never about its author.

### 5. Offer to fix — never apply unasked

End by *offering* the fixes; wait for explicit confirmation before touching anything. When confirmed, work non-destructively so the original stays available for before/after comparison:

- **Code — decide in this order:**
  1. **Simple, self-contained chart** (a script, notebook, or qmd producing one or few static charts)? → **In-script copy**: append a labeled chunk/section (e.g. `# ---- reviewed after chart review ----`) producing the revised chart below the original, reusing data/theme state — it may build on the original objects. No separate file, no copy to drift.
  2. **Complex or live artifact** (scrollytelling piece, dashboard, webpage, multi-file build that runs or will run soon)? → **Fix in place** on the real files — never a duplicate artifact next to something live. The safety snapshot comes from version control (step 3), not from a copy.
  3. **Safety snapshot, either path**: if the project uses git, commit (or branch) the current state first — the diff/PR is the before/after trail. If not under version control, copy the affected file(s) once, say so, then fix in place. In-script copies under git still get committed: version control wraps all of it.

Fix following the tool skill (`advanced-ggplot2`, `web-dataviz`, …), re-render, and re-check that flagged caveats are gone.
- **Image only**: describe the fixes, or rebuild the chart as a *new* file from the data — never modify or replace the original image.
- Present the fixed version next to the original (or the diff), so the improvement is verifiable.

## Verification

- Every flagged caveat names its evidence (element + value/label).
- Every "Fine when" exception was considered before flagging.
- Severity ordering is correct: misleading findings lead.
- The review works standalone: a reader who hasn't seen the review process can act on it.
- Fixes were offered, not applied unasked; originals preserved for comparison.
