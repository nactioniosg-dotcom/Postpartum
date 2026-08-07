# Ad 5 — Wear It Down Dark Hero

| product | persona | angle | format | hook | subline | trust-line |
| --- | --- | --- | --- | --- | --- | --- |
| Hair Potion | chemically-treated-thinning (solution-aware, avoid pain/embarrassment/insecurity) | confidence-with-hair | Minimal asymmetric hero on a deep espresso radial-gradient background: left-aligned hook, large product right, subline + trust line lower left | "Wear it down again. Not pinned up to hide the thin spots." | "The Bara'a Hair Potion clears root congestion so new hair fills back in, and you stop styling around it." | "4.8 stars · 146 reviews · 90 day guarantee" |

**Method (2026-08-07, superseding the original):** real HTML/CSS composition, screenshotted
with Playwright at 1640x2050 (4:5). Product: `inputs/media/product_cutout_transparent.png`
(background removed from the client's actual bottle photo). Fonts: real Fraunces + Hanken
Grotesk.
**Source:** `inputs/media/brand/ad_html/5_darkhero.html`

## Why this replaced the original

See `1_..._ChecklistComparison.md` for the full explanation. This ad's original v1 mangled the
brand logo mark on the label ("Baro's" instead of "Bara'a"); v2 fixed it with stronger prompt
constraints, but both versions were built on the wrong (Shopify) product photo. Rebuilt as a
real composite on the client's actual bottle. This was also the proof-of-concept ad for the
whole pipeline switch: a dark, asymmetric, left-aligned composition, deliberately unlike every
cream-background centered layout in the rest of the original batch.

## Revision history

- v1 (Nano Banana Pro): distorted logo mark ("Baro's").
- v2 (Nano Banana Pro): fixed logo mark, still on the wrong bottle photo.
- **v3 (current): rebuilt as a real HTML/CSS composite on the client's actual product photo.**
