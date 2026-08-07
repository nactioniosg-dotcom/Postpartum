# Ad 5 — Wear It Down Hero

| product | persona | angle | format | hook | subline | trust-line |
| --- | --- | --- | --- | --- | --- | --- |
| Hair Potion | chemically-treated-thinning (solution-aware, avoid pain/embarrassment/insecurity) | confidence-with-hair | Minimal hero: large hook, large centered product, subline + trust line, no other blocks | "Wear it down again. Not pinned up to hide the thin spots." | "The Bara'a Hair Potion clears root congestion so new hair fills back in, and you stop styling around it." | "4.8 stars. 146 reviews. 90 day guarantee." |

**Model:** Higgsfield Nano Banana Pro (`nano_banana_pro`) · 2K · 4:5
**References:** `inputs/media/product_cutout_front.png`, `inputs/media/brand/type_sheet.png` (FONT reference only)

## Prompt used (final, v2 — fixes v1's distorted logo mark)

```
Task: Create 1 2K, 4:5 static image ad.

Composition: Solid cream background (#F8F5EC). Top 26%: hook, centered, generous white space
around it. Middle 46%: the Bara'a Hair Potion bottle (reference product image), moderate-large
scale, centered upright with a soft drop shadow, nothing else beside it. Bottom 28%: subline
centered, trust line below it.

Text:
Hook: "Wear it down again. Not pinned up to hide the thin spots."
Subline: "The Bara'a Hair Potion clears root congestion so new hair fills back in, and you
stop styling around it."
Trust line: "4.8 stars. 146 reviews. 90 day guarantee."
Typography notes follow.

Design: Hook in Fraunces font, weight 500, espresso (#342008), large, centered, generous line
height. Subline in Fraunces italic font, weight 400, caramel-deep (#7E5430), centered, medium.
Trust line in Hanken Grotesk font, weight 700, uppercase, small, caramel (#9E6A3D), centered,
letter-spaced. Minimal, uncluttered, one clear focal path straight down the center. The second
reference image is a FONT reference only, showing Fraunces and Hanken Grotesk letterforms; do
not place it in the ad, only copy the letterforms.

Constraints: Single image. The product bottle is the first reference image: copy it exactly,
unchanged, at a moderate scale (not oversized), including its label artwork and every word of
label text pixel-for-pixel as shown, especially the small green-and-orange "Bara'a" logo mark
at the top of the label, which must read exactly "Bara'a", not any other spelling. Also copy
exactly: "HAIR POTION", "A Father's Secret", the lavender illustration, "100 ml / 3.38 fl oz.".
Do not regenerate, redraw, restyle, or invent any label text on the bottle. No faces, no real
people. No logos beyond the product's own label. No URLs. Natural undistorted proportions.

File name: 5_4x5_Baraa_ChemicallyTreatedThinning_ConfidenceWithHair_WearItDownHero_v2
```

## Revision note

v1 rendered the small brand logo mark as "Baro's" instead of "Bara'a." v2 fixed by scaling the
product down slightly and calling out the logo mark explicitly in the constraint. Kept as the
final/only saved version.
