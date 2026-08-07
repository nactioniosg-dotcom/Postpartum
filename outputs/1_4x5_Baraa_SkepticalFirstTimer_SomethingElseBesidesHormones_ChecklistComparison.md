# Ad 1 — Checklist Comparison

| product | persona | angle | format | hook | subline | row-1 | row-2 | row-3 | row-4 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Hair Potion | skeptical-first-timer (solution-aware, overwhelmed by a flooded market) | something-else-besides-hormones | Comparison checklist: hook top, 4-row X/check comparison list, product + subline bottom | "Tried every postpartum hair fix on the internet and still shedding?" | "The one step postpartum mums keep missing." | "Hormones: real, not fixable" | "Supplements: never reach the scalp" | "Waiting it out: doesn't clear anything" | "Bara'a Hair Potion: clears what's blocking new hair" (emphasized) |

**Model:** Higgsfield Nano Banana Pro (`nano_banana_pro`) · 2K · 4:5
**References:** `inputs/media/product_cutout_front.png` (product), `inputs/media/brand/type_sheet.png` (font, marked FONT reference only)

## Prompt used (final, v2 — fixes v1's distorted product label)

```
Task: Create 1 2K, 4:5 static image ad.

Composition: Solid cream background (#F8F5EC). Top 22%: hook, centered. Middle 43%: 4 stacked
comparison rows, left-aligned, full width minus 10% side margins, even vertical gaps. Bottom
35%: the Bara'a Hair Potion bottle (reference product image), smaller scale, centered upright
with a soft drop shadow, subline directly beneath it.

Text (sentence case unless noted):
Hook: "Tried every postpartum hair fix on the internet and still shedding?"
Row 1: "Hormones: real, not fixable"
Row 2: "Supplements: never reach the scalp"
Row 3: "Waiting it out: doesn't clear anything"
Row 4 (emphasized): "Bara'a Hair Potion: clears what's blocking new hair"
Subline: "The one step postpartum mums keep missing."
Typography notes follow.

Design: Hook in Fraunces font, weight 500, espresso (#342008), large, centered. Rows 1 to 3 in
Hanken Grotesk font, weight 600, espresso-soft (#5C4D42), each with a small thin X icon to its
left. Row 4 in Hanken Grotesk font, weight 700, white text, on a solid caramel (#9E6A3D)
rounded rectangle background spanning the row, with a small white check icon to its left.
Subline in Fraunces italic font, weight 400, caramel-deep (#7E5430), centered. Generous even
margins, nothing crowded. The second reference image is a FONT reference only, showing
Fraunces and Hanken Grotesk letterforms; do not place it in the ad, only copy the letterforms.

Constraints: Single image. The product bottle is the first reference image: copy it exactly,
unchanged, at its real proportions, including its label artwork and every word of label text
pixel-for-pixel as shown ("Bara'a", "HAIR POTION", "A Father's Secret", lavender illustration,
"100 ml / 3.38 fl oz."). Do not regenerate, redraw, restyle, or invent any label text on the
bottle. No logos beyond the product's own label. No URLs. Natural undistorted proportions.

File name: 1_4x5_Baraa_SkepticalFirstTimer_SomethingElseBesidesHormones_ChecklistComparison_v2
```

## Revision note

v1 rendered with distorted product label text ("A Bebur'A Genn", "300 ml"). v2 fixed by
scaling the product down slightly and adding an explicit pixel-for-pixel label-text
constraint. Kept as the final/only saved version.
