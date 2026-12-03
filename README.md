# dataviz-skills 📈🧙‍♂️

Reusable AI **skill files** for data visualization, distilled from the [ggplot2 [un]charted](https://www.ggplot2-uncharted.com) course and years of publication-grade dataviz practice.

Each skill is a plain `SKILL.md` with YAML frontmatter, following the widely adopted agent-skills convention. Drop them into any AI provider that supports skills (Claude Code: `.claude/skills/`, Vibe, Cursor, …) or paste them into a system prompt.

## Skills

| Skill | Scope |
|---|---|
| **dataviz-principles** | Tool-agnostic design principles: chart choice, color semantics, titles, layout, honesty — no code |
| **advanced-ggplot2** | Publication-ready plots with ggplot2: coding conventions, theming, palettes, annotations, maps, export, and a mandatory verification pipeline (contrast, colorblind, grayscale) |
| **web-dataviz** | HTML-driven interactive visualizations: plain HTML+D3 boilerplate, SCSS structure, Svelte setup, scrollytelling (IntersectionObserver/scrollama), embedding, a11y & deployment |
| **interactive-ggiraph** | Interactive ggplot2 with ggiraph: tooltip design, hover/zoom effects, sizing for embedding, lean self-contained HTML export, verification |
| **quarto-reporting** | Branded Quarto documents via `_brand.yml`: project setup, brand colors/typography, figures with alt text, cross-references, publishing |
| **dataviz-workflow** | Project setup & tracking: change-tracking notepad, directory scaffold, and pre-build briefs (technical & theoretical) — no code |
| **ggplot2-uncharted-drafter** | Internal skill for drafting lessons of the ggplot2 [un]charted course in `.tsx` (house style, components, exercises) |
| **typography** | Typeface choice with intent: mainstream-avoidance with reasoned exceptions, curated free-font sources, pairing principles, UI/UX type rules — no code |
| **chart-review** | Post-hoc chart critique: 61-caveat checklist (Data to Viz flashcards), severity-ranked evidence-based fixes — no code. Caveat reference & roast concept from Yan Holtz ([holtzy/dataviz-skills](https://github.com/holtzy/dataviz-skills), MIT) |

## How they fit together

The toolkit covers the full lifecycle of a dataviz piece. Typical flows:

- **Static chart/report**: `dataviz-workflow` (brief + notepad) → `dataviz-principles` (design decisions) → `advanced-ggplot2` (implementation) → verification per skill
- **Typeface/brand voice**: `typography` (choice: avoid-list, sources, `1Il`/`esca` checks) → applied via the tool skill at hand (`advanced-ggplot2`, `web-dataviz`, `quarto-reporting`)
- **Critique/audit**: `chart-review` (describe → 61 caveats → severity-ranked findings) → fixes via the tool skill; also pairs with the workflow notepad to record findings and decisions
- **Branded deliverable**: add `quarto-reporting` (document, brand.yml, publis
hing) with figures built per `advanced-ggplot2`
- **Interactive piece**: `dataviz-principles` → `web-dataviz` (D3/ECharts/Svelte, scrollytelling, deployment) or `interactive-ggiraph` (ggplot2-native tooltips/hover in HTML & embedded widgets)
- **Course lesson**: `ggplot2-uncharted-drafter` alone (course repo required)

Principles of the toolkit:
- **Suggestions, not laws** — every rule has a documented escape hatch when reasoning is valid and it improves storytelling and readability
- **Honesty across the spectrum** — from analytical to expressive, real data and honest framing are non-negotiable
- **Reasoning lives in `dataviz-principles`; mechanics live in the tool skills** — cross-referenced, never duplicated

## Install

```bash
git clone https://github.com/z3tt/dataviz-skills.git

# e.g. for Claude Code — copy the whole skill dir, not just SKILL.md
# (quarto-reporting ships references/brand-yml.md alongside SKILL.md):
mkdir -p ~/.claude/skills
cp -r dataviz-skills/dataviz-principles ~/.claude/skills/
```

For Vibe, point `skill_paths` in `~/.vibe/config.toml` at the cloned repo root instead — it picks up every skill folder automatically.

## Usage notes

**Works in any AI tool — no code needed** (`— no code` in the table): `dataviz-principles`, `typography`, `chart-review`, `dataviz-workflow` — plain markdown; paste into a system prompt or load as context.

**Needs a code-capable assistant**: `advanced-ggplot2` (R), `interactive-ggiraph` (R; export internals at best-practice level), `web-dataviz` (HTML/JS), `quarto-reporting` (Quarto + rendering).

**Restricted**: `ggplot2-uncharted-drafter` — only useful with access to the course repo.

## Development

Lint skill frontmatter (inline `name` matching the directory, `description` ≤ 1024 chars, `metadata` present) and stale skill-name references — stdlib only, no dependencies:

```bash

python3 scripts/check_skills.py
```

## License

[MIT](LICENSE) — free to use, adapt, and redistribute.
