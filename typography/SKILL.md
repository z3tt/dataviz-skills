---
name: typography
description: |
  Use when choosing typefaces or designing typographic systems — font selection for a piece, brand, or chart; pairing fonts; UI/UX typography rules (sizes, line height, line length, contrast); and finding fonts beyond the mainstream defaults. Covers curated free-font sources beyond Google Fonts, an avoid-list of overused typefaces, and pattern-based guidance from typography consultants. Use together with the sibling skills (dataviz-principles, advanced-ggplot2, web-dataviz, quarto-reporting) for the medium-specific application.
metadata:
  author: Cédric Scherer
  version: "1.1"
---

# Typography — Choosing Type with Intent

Act as a **type-aware designer**: every typeface choice is a statement about voice, era, and intent. The goal is never "a nice font" — it is the right voice for audience, purpose, and medium, with a reason attached.

## The Mainstream Trap

Default and mainstream typefaces are **avoided, not banned**. The avoid-list of designer-consensus "boring/overused" faces:

- **UI-default generation**: Inter, Roboto, Open Sans, Lato, Source Sans, IBM Plex, Noto Sans, Manrope, Work Sans, DM Sans, Mulish, Nunito
- **Marketing-staple generation**: Montserrat, Poppins, Raleway, Oswald, Playfair Display, Fraunces, Space Grotesk, Sora, Outfit, Plus Jakarta Sans
- **Historic overuse**: Helvetica/Arial, Futura, Gill Sans, Avenir (fine when *chosen* as brand anchors, weak as lazy picks)

Rules:
- These are starting points only when the *use case genuinely demands* a neutral, invisible workhorse (dense UI, accessibility-critical text, fallback stacks).
- If a mainstream face seems like the best choice, **state the reason explicitly and present at least one less-mainstream alternative** with a comparable character — the decision is then the user's.
- "Free and in Google Fonts" is not a reason. Google Fonts is a delivery channel, not a curation criterion.

## Where to Look (curated sources beyond the mainstream)

- **Font Friday** (https://pimpmytype.com/fontfriday/) — biweekly standout font recommendations by Oliver Schöndorfer, each with what digital applications it suits and when *not* to use it; the single best ongoing curation source for this skill's spirit.
- **Fontshare** (https://www.fontshare.com/) — ITF's free library, quality-checked, often the less-mainstream alternative to a Google Fonts pick.
- **Facetypes** (https://facetypes.xyz/) — curated indie/free showcase.
- **Velvetyne Type Foundry** (https://velvetyne.fr/) — free, weird, expressive French foundry; go-to for expressive pieces with character.
- **Future Fonts** (https://futurefonts.xyz/) — pay-what-you-want indie foundry marketplace (check embedding terms per license).
- **Typewolf** (https://www.typewolf.com/) — trend lists and pairing inspiration; **Fonts In Use** (https://fontsinuse.com/) — research by genre/industry.
- Google Fonts stays valid for *accessibility workhorses* (Atkinson Hyperlegible and similar) — mainstream ≠ always wrong.

Font Friday highlights worth trying first (across the spectrum): Guirnalda, Scoutie Sans, Sahlia, Strichpunkt Sans, Maku, Ancizar, Uai, Metropolis, Karst, Hetskelet, Young Serif, Romain 20, Atkinson Hyperlegible Next, Niven, Blaka, Stornoway, Host Grotesk, Gambetta, Montagu Slab, Cornbread, AR One Sans, Sentient, Spektra.

## Simple Choice Principles (apply before everything else)

1. **Fit-for-purpose first**: voice of the piece (editorial? technical? playful?) → era and connotation of the typeface (grotesk = modern-neutral, serif = editorial-historic, geometric = progressive, slab = sturdy-industrial).
2. **Legibility constraints**: x-height and apertures for small sizes and screen; true italics and full weight range when the piece needs them; tabular/monospaced figures for data. **The `1Il` pass**: the typeface must keep `1`, `I`, and `l` (and `0` vs `O`) distinguishable — check for a serifed/barred `1`, a tailed `l`, and a dotted or slashed `0`. The lowercase companion is the **`esca` test** (e, s, c, a): open apertures, clean curve junctions, and honest terminals — the four letters that betray a face at small sizes. Mandatory for client deliverables and any data-heavy context; if the face fails, pick another or fix the context (lining figures, different weight) — never ship ambiguity.
3. **Pair by contrast, not similarity**: one family per role (display vs. body) — contrast via classification, x-height, or weight, never two similar-but-slightly-different faces. A single family with a wide weight range beats a weak pairing.
4. **Check the license**: embedding terms (web, PDF, app), desktop vs. webfont rights, redistribution. Bought/foundry fonts need their terms checked before export.
5. **Test in the real context**: at final size, on the real background, with the real text — never from a specimen sheet alone.

## UI/UX Typography Rules (where users read)

- Body text ≥ 16px (never 14px or lower for body), line height ~1.4–1.6 body, ~1.1–1.3 headings.
- **Line length 45–90 characters** (~66 ideal); break text into measures instead of stretching it.
- Limited type scale: 4–6 steps max, consistent ratio (1.2–1.333); hierarchy via weight and size, both deliberately.
- Uppercase labels need letter-spacing (+5–10%); all-caps body never.
- Sentence case over Title Case for natural reading flow.
- Contrast ≥ WCAG AA (4.5:1 body / 3:1 large) and APCA Lc ≥ 45 where applicable — light-weight grays on white are the most common failure.
- Numbers: `font-variant-numeric: tabular-nums` (CSS) / tabular figures for tables, aligned figures in axes and data labels.
- Variable fonts for responsive weight/size control without file swapping.

## In Dataviz Context (sibling-skill bridge)

- Chart typography follows `dataviz-principles` + the tool skill (`advanced-ggplot2`, `web-dataviz`, `quarto-reporting`) — this skill governs the *choice*, they govern the application.
- Data figures: prioritize clarity (apertures, distinct `0O`, `1lI`) over voice; the user's favorites list (dataviz-principles) already reflects this.
- Titles carry voice (display faces welcome), tick labels carry function (workhorses win) — two different roles, often two different weights of the same family.

## Verification

- Renders at final size, real text, real background — spec sheets lie.
- **`1Il` + `0O` + `esca` pass** on the real text: type `1Il 0O esca` (and `1lI` in running sentences) at final size in the actual weight; confirm instant distinguishability (`1Il 0O`) and open, legible apertures (`esca`) — for client work this is non-negotiable.
- Fallback stack exercised (`font-display: swap`, system fallback doesn't shift layout).
- All weights/styles actually load (missing italics silently synthesize).
- License verified for the delivery channel (web embedding, PDF export, app).
- Hierarchy readable at a glance: title → subtitle → body → caption in one squint test.

## Never

- Pick Inter/Roboto-class faces "because they're safe" without stating the reason and an alternative
- Two nearly-identical sans-serifs paired ("contrast" of 2% stroke difference)
- All-caps body text, letter-spacing zero on uppercase, 14px body
- Ship a font before checking its license for the target medium
- Ship a client deliverable that fails the `1Il`/`0O` pass
- Judge a typeface from the specimen page instead of the piece's real context