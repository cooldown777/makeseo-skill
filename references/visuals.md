# Visuals: featured images and infographics

makeseo draws every non-photo image itself. **No pixel comes from an image-AI
model**: those garble text, invent numbers and change style run to run. Each
image is built from data: spec → template → SVG → WebP. The binding blueprint
lives in the product repo at `blueprints/blog-visuals.md` (renderer 5, the
**minimum quality standard since 2026-09-28**).

## What an article gets

| Image | Format | Notes |
|---|---|---|
| Featured image (header) | 1200 × 630 (1.91:1), delivered at 2× | Native Open-Graph size, so no platform crops it. Title and motif sit in a safe zone that also survives 2:1 (X) and 16:9 crops. WebP in the article, PNG as `og:image` / CMS featured image |
| Infographics (0–3 per article) | two versions per graphic: `wide` (736 px column, 2×) and `narrow` (360 px, 3×) | Served via `<picture>`; text stays ≥ 13 px on a phone. Targets that strip `<picture>` (Webflow rich text, Wix) get the narrow version |

## Infographic types (from the article's own blocks, never invented)

| Type | Built from | Rule |
|---|---|---|
| Process | step guide, step/flow figure | order matters |
| Timeline | step guide | only if **every** step carries a time marker (week 1, Q2, 2026) |
| Comparison | 2-option table, pros/cons | pros/cons get +/–, A vs. B gets neutral bullets |
| Table | 3–4-option table | ✓/– only in rows that use them; a dash next to text is a missing value → no graphic |
| Stats | key facts, stat figure | every value verbatim from the article **and** a source, shown under the graphic |
| Checklist | checklist | 3–7 items |
| Framework | 2×2 matrix with named axes, pyramid | axes/levels must be named in the block |

Nothing is shortened: a text that does not fit at the minimum size drops the
graphic (with a logged reason) instead of getting an ellipsis.

## Variety across ~30 posts a month

Same tokens, same font (Plus Jakarta Sans), same safe zones, but three axes vary:
arrangement (title left/right), panel shape (rounded, circle, full-bleed,
neutral) and motif variant (3 per motif family). Selection is deterministic from
the title and avoids the project's recent variants: never the same header twice
within 6 posts, always ≥ 2 axes different from the previous post. Infographics
alternate layouts per type (e.g. process as rail vs. numbered cards).

## Brand

- The graphic carries the **customer's** brand color (contrast-checked ≥ 4.5 : 1
  on white and on its own tint). Without a detected brand it is **neutral**
  (ink), never makeseo violet.
- The mascot Scout appears only on makeseo.co's own blog.
- Local, physical topics (a trade, a shop, a studio) keep a real hero **photo**
  instead of a drawn header: that builds more trust (E-E-A-T experience).

## Quality gate (every image, before it is stored)

G1 nothing overflows · G2 no content touches the edge (pixel check) · G3 header
safe zone · G4 contrast · G5 minimum font size · G6 only brand tokens (no makeseo
violet on customer articles) · G7 values verbatim, no "…" · G8 file size (header
WebP ≤ 180 kB, infographic ≤ 140 kB per version). A failed check tries the next
layout; if none passes, the article ships without that image, never with a
broken one.

## What this means for an agent

- Don't ask makeseo to "add a chart" with numbers the article doesn't contain.
  Graphics only visualize existing blocks.
- `featured_image_url` (via `PUT /articles/:id`) may be replaced with your own
  photo; a drawn header is not required.
- If an article has no infographic, it usually lacked a suitable block
  (e.g. a comparison with only one point per side). Add the content first.
