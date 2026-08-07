# Ad 7 — Strikethrough Reveal

| product | persona | angle | format | statement | correction | subline | trust-line |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Hair Potion | chemically-treated-thinning (solution-aware, avoid pain/embarrassment/insecurity) | confidence-with-hair ("My hair controls my confidence") | Typographic edit-mark reveal: large statement with one word struck through and hand-corrected, product below, subline + trust line | "My hair controls my confidence" | "controls" struck through, replaced with "listens to" | "The Bara'a Hair Potion clears what's been calling the shots: a congested, damaged scalp." | "11 plant oils. Zero fillers. 90 day guarantee." |

**Model:** Higgsfield Nano Banana Pro (`nano_banana_pro`) · 2K · 4:5 · first attempt, no revision needed
**References:** `inputs/media/product_cutout_front.png`, `inputs/media/brand/type_sheet.png` (FONT reference only)

## Prompt used

```
Task: Create 1 2K, 4:5 static image ad.

Composition: Solid cream background (#F8F5EC). Top 40%: a large bold typographic statement,
centered, styled like an edited manuscript line: the words "MY HAIR CONTROLS MY CONFIDENCE"
set large, with a single hand-drawn caramel line struck through the word "CONTROLS", and the
replacement word "LISTENS TO" handwritten in a smaller caramel marker-style script just above
the strikethrough, like a proofreading correction. Middle 38%: the Bara'a Hair Potion bottle
(reference product image), centered upright with a soft drop shadow. Bottom 22%: subline
centered, trust line below it.

Text:
Main statement (large, struck through as described): "My hair controls my confidence" with
"controls" struck through
Handwritten correction (small, above the strikethrough): "listens to"
Subline: "The Bara'a Hair Potion clears what's been calling the shots: a congested, damaged
scalp."
Trust line: "11 plant oils. Zero fillers. 90 day guarantee."
Typography notes follow.

Design: Main statement in Fraunces font, weight 600, espresso (#342008), large, centered,
generous line height. Strikethrough line and handwritten correction word in caramel (#9E6A3D),
the correction in a casual script style distinct from Fraunces, small, sitting just above the
struck word like a real edit mark. Subline in Fraunces italic font, weight 400, caramel-deep
(#7E5430), centered, medium. Trust line in Hanken Grotesk font, weight 700, uppercase, small,
caramel, centered, letter-spaced. Even margins, nothing crowded. The second reference image is
a FONT reference only, showing Fraunces and Hanken Grotesk letterforms; do not place it in the
ad, only copy the letterforms.

Constraints: Single image. The product bottle is the first reference image: copy it exactly,
unchanged, at its real proportions, including its label artwork and every word of label text
pixel-for-pixel as shown ("Bara'a", "HAIR POTION", "A Father's Secret", lavender illustration,
"100 ml / 3.38 fl oz."). Do not regenerate, redraw, restyle, or invent any label text on the
bottle. No faces, no real people. No logos beyond the product's own label. No URLs. Natural
undistorted proportions.

File name: 7_4x5_Baraa_ChemicallyTreatedThinning_HairControlsConfidence_StrikethroughReveal
```
