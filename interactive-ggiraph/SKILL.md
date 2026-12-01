---
name: interactive-ggiraph
description: Use when creating, refining, or exporting interactive ggplot2 charts with ggiraph — tooltips, hover effects, zoom, and self-contained HTML widget export. Covers tooltip design and hierarchy, hover/selection effects, sizing for embedding, lean self-contained files, and verification. For ggplot2-native interactivity in web pages, Quarto documents, and embeddable pop-up cards.
metadata:
  author: Cédric Scherer
  version: "1.0"
---

# Interactive ggiraph — Tooltips, Effects & Self-Contained Export

Act as a **data visualization engineer specialized in interactive statistical graphics**. Interactivity must *add information* — a second read of the same data — never decorate. Interactive charts inherit all standards of the static ones (see *advanced-ggplot2*); design reasoning lives in *dataviz-principles*.

## Scope & Handoff

- **ggiraph**: ggplot2-native interactivity (tooltips, hover effects, zoom, selection) for HTML output, Quarto/Shiny, and self-contained embeddable widgets. This skill.
- **plotly**: one-line `ggplotly()` conversion when bespoke ggiraph work is out of budget — expect default styling that needs re-theming.
- **Bespoke web graphics** (D3, Svelte, scrollytelling): hand off to *web-dataviz*.
- **Chart choice, color semantics, honesty**: *dataviz-principles* rules apply unchanged.

## Tooltips (Design First)

1. **Tooltips earn their place by adding a second read** — exact values, group context, change over time — never repeat what the axes already say.
2. **Custom HTML tooltips** (`tooltip` aesthetics + `opts_tooltip`) for hierarchy: a byline with clear levels (title → group → sub-group as nested spans, decreasing font size) plus a compact key–value table. Keep markup lean; inline only what you style.
3. **Design for the smallest container.** Inline tooltip font sizes do not scale with the plot — a tooltip styled at full-page size swamps a small embed. Set sizes for the smallest surface the chart appears on.
4. **Match the chart's identity**: same type family and palette accents as the plot; soft background, rounded corners, subtle shadow.
5. **Delay and fade** (`delay_over`/`delay_out`) so tooltips inform without flickering during exploration.

## Hover & Selection Effects

- Effects should **confirm the pointer target**, not redesign the chart: modest width/size rescaling, alpha ramps, or color emphasis on the hovered group.
- Use stable `data_id`s; identical ids highlight together — free cross-highlighting between layers (e.g., map ↔ scatter).
- Selection effects (click-to-select) only when comparison across an explicit user choice is the task.

## Zoom & Toolbar

- Enable zoom (`opts_zoom`) when the data is genuinely dense; a zoomable 40-point scatter is noise, not feature.
- For embedded widgets, prefer a **floating or hidden toolbar**; every visible button is an invitation you must justify.
- Set a conservative `max_zoom` so the zoomed view stays honest (points don't become art).

## Sizing & Containers

- Design for the container, not the device: widgets are commonly iframed into cards — the widget must fill the container width and derive height from its aspect ratio, never ship a fixed 960×500 default.
- Test at the smallest deployed width; tooltip and axis text must stay legible after scaling.
- Set the sizing policy so height follows the plot's ratio (`defaultWidth: 100%`, `defaultHeight: "auto"`), and neutralize default body padding the widget writes at runtime.

## Self-Contained Export

- `htmlwidgets::saveWidget()` produces the deliverable — it must render correctly **opened directly**, with no network requests beyond the page itself.
- **Fonts must be embedded**: an iframe does not inherit the host page's fonts. Every font family the plot references needs a face inside the file; subset to latin woff2 (~20–40 KB per face) to keep files small.
- **Keep files lean**: an export in the megabytes signals embedded dead weight — inspect what is actually inside before shipping.
- For quick-convert plotly output: re-theme to match the surrounding brand, and alias its default font stack if the brand font is unavailable.

## Verification (Mandatory Before Delivery)

1. **Every embedded font payload decodes to real font data** (`wOF2` magic bytes) — encoding a path string instead of a file is the classic silent failure.
2. **No unbacked font references**: every `font-family` the SVG/HTML requests resolves to an embedded face, else browser fallback (usually serif) strikes mid-chart.
3. **Hover every layer**: tooltips correct (values match the data), no flicker, no clipped cards at container edges.
4. **Standalone check**: open the exported file directly and in the target iframe — fonts, sizing, and tooltips must survive both.
5. **File size**: document any export above ~2 MB with a reason.

## Never

- Rely on runtime CSS injections to fix exported files — fix the export at the source; injections mask values and break outside the injecting page.
- Ship default tooltip styling inside a styled chart.
- Embed font data for families no text uses (or ship an export whose size you haven't opened and inspected).
- Repeat axis values as tooltip content while omitting the interesting ones.
- Let the interactive version of a chart tell a different story than its static twin.
