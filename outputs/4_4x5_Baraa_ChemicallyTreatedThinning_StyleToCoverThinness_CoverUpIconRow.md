# Ad 4 — Cover-Up Icon Row

| product | persona | angle | format | hook | subline | trust-line |
| --- | --- | --- | --- | --- | --- | --- |
| Hair Potion | chemically-treated-thinning (solution-aware, avoid pain/embarrassment/insecurity) | style-to-cover-thinness | Vertical icon list (SVG line icons: bun, side part, extensions) on a linen background, large product right column, subline + trust line | "The bun isn't a hairstyle. It's how I hide how thin it's gotten." | "The Bara'a Hair Potion targets thinning at the root, so you can skip the cover-up styles for good." | "11 plant oils · zero fillers · 90 day guarantee" |

**Method (2026-08-07, superseding the original):** real HTML/CSS composition, screenshotted
with Playwright at 1640x2050 (4:5). Product: `inputs/media/product_cutout_transparent.png`
(background removed from the client's actual bottle photo). Fonts: real Fraunces + Hanken
Grotesk.
**Source:** `inputs/media/brand/ad_html/4_iconrow.html`

## Why this replaced the original

See `1_..._ChecklistComparison.md` for the full explanation. This ad's Nano Banana Pro render
was clean on its own terms, but it was still built on the wrong (Shopify) product photo, not
the client's real bottle. Rebuilt as a real composite on the client's actual bottle, on a warm
linen background with a horizontal two-column layout to keep it visually distinct from the
other list-style ad in this batch.

## Revision history

- v1 (Nano Banana Pro): clean render, but on the wrong bottle photo.
- **v2 (current): rebuilt as a real HTML/CSS composite on the client's actual product photo.**
