# Ad 7 — Strikethrough Reveal

| product | persona | angle | format | statement | correction | subline | trust-line |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Hair Potion | chemically-treated-thinning (solution-aware, avoid pain/embarrassment/insecurity) | confidence-with-hair ("My hair controls my confidence") | Typographic edit-mark reveal on a soft blush background: large statement with one word struck through and hand-corrected, product offset bottom-right, subline + trust line | "My hair controls my confidence" | "controls" struck through, replaced with "listens to" (handwritten script) | "The Bara'a Hair Potion clears what's been calling the shots: a congested, damaged scalp." | "11 plant oils · zero fillers · 90 day guarantee" |

**Method (2026-08-07, superseding the original):** real HTML/CSS composition, screenshotted
with Playwright at 1640x2050 (4:5). Product: `inputs/media/product_cutout_transparent.png`
(background removed from the client's actual bottle photo). Fonts: real Fraunces + Hanken
Grotesk + Caveat (handwritten correction).
**Source:** `inputs/media/brand/ad_html/7_strikethrough.html`

## Why this replaced the original

See `1_..._ChecklistComparison.md` for the full explanation. This ad's Nano Banana Pro render
was clean on its own terms, including the strikethrough typographic device, but on the wrong
(Shopify) product photo. Rebuilt as a real composite on the client's actual bottle, on a
distinct soft blush background with the product offset to the bottom-right instead of
dead-center, so the composition doesn't repeat the centered-hero layout used elsewhere in the
batch.

## Revision history

- v1 (Nano Banana Pro): clean render, but on the wrong bottle photo.
- **v2 (current): rebuilt as a real HTML/CSS composite on the client's actual product photo.**
