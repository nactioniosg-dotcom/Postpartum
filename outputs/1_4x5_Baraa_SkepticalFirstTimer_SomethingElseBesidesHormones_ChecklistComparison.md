# Ad 1 — Checklist Comparison

| product | persona | angle | format | hook | subline | row-1 | row-2 | row-3 | row-4 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Hair Potion | skeptical-first-timer (solution-aware, overwhelmed by a flooded market) | something-else-besides-hormones | Comparison checklist: hook top, 4-row X/check comparison list, product + subline bottom | "Tried every postpartum hair fix on the internet and still shedding?" | "The one step postpartum mums keep missing." | "Hormones: real, not fixable" | "Supplements: never reach the scalp" | "Waiting it out: doesn't clear anything" | "Bara'a Hair Potion: clears what's blocking new hair" (emphasized) |

**Method (2026-08-07, superseding the original):** real HTML/CSS composition, screenshotted
with Playwright at 1640x2050 (4:5). The product is the client's actual bottle photo
(`inputs/media/Baraa_Bottle_White_FINAL.png`, background removed via Higgsfield to
`inputs/media/product_cutout_transparent.png`) placed as a true image element, not
AI-regenerated. Text is real HTML text in the brand's actual Google Fonts (Fraunces + Hanken
Grotesk), not model-guessed letterforms.
**Source:** `inputs/media/brand/ad_html/1_checklist.html` (+ shared tokens in `_shared.css`)

## Why this replaced the original

The first version of this ad (and all others in this batch) was generated whole-cloth by
Higgsfield Nano Banana Pro from a text prompt plus reference images. Two problems surfaced:

1. **Wrong product photo.** The reference image came from the Shopify product page, which
   turned out to show an outdated bottle design (wrapped cream label, lavender illustration,
   colored logo). The client's real current bottle has no wrapped label — text and the logo
   are printed directly on the glass in white ink. See the correction in
   `inputs/baraa-hair-potion-research.md`.
2. **Not a real composite.** Even with the right photo, the model repaints a bottle that
   resembles the reference rather than placing the actual pixels, which is also why label
   text kept garbling across the batch (see prior revision note below). And because every ad
   leaned on the same model defaults (cream background, centered bottle, same font
   treatment), the batch read as visually repetitive despite different copy/layout blocks.

Rebuilding as an HTML/CSS composite fixes both: the product is guaranteed to be the client's
real photo, and every ad in this batch now has a genuinely distinct background, layout, and
color treatment (see the other 6 records in this folder).

## Revision history

- v1 (Nano Banana Pro): distorted product label text ("A Bebur'A Genn", "300 ml").
- v2 (Nano Banana Pro): fixed label via stronger constraints, but still on the wrong
  (Shopify) bottle photo and still a repaint, not a real composite.
- **v3 (current): rebuilt as a real HTML/CSS composite on the client's actual product photo.**
