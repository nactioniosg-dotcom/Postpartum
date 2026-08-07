# Ad 2 — Mechanism Diagram

| product | persona | angle | format | hook | subline | diagram-left | diagram-right |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Hair Potion | skeptical-first-timer (solution-aware, overwhelmed by a flooded market) | something-else-besides-hormones | Scalp cross-section mechanism diagram: hook top, two labeled follicle diagrams (blocked vs clear), product + subline bottom | "Every postpartum hair product treats the same wrong cause." | "Confinement traps buildup on the scalp. The Bara'a Hair Potion is made to clear it so new hair can grow through." | "Congested" | "Clear" |

**Model:** Higgsfield Nano Banana Pro (`nano_banana_pro`) · 2K · 4:5
**References:** `inputs/media/product_cutout_front.png` (product), `inputs/media/brand/type_sheet.png` (font, marked FONT reference only)

## Prompt used (final, v2 — fixes v1's distorted product label)

```
Task: Create 1 2K, 4:5 static image ad.

Composition: Solid cream background (#F8F5EC). Top 18%: hook, centered. Middle 40%: two simple
labeled abstract scalp cross-section diagrams side by side, left diagram showing a follicle
blocked by a dense tangled buildup layer, right diagram showing a clear open follicle with a
new hair strand emerging, a small arrow between the two diagrams. Bottom 38%: the Bara'a Hair
Potion bottle (reference product image), smaller scale, centered upright with a soft drop
shadow, subline beneath it.

Text:
Hook: "Every postpartum hair product treats the same wrong cause."
Left diagram label: "Congested"
Right diagram label: "Clear"
Subline: "Confinement traps buildup on the scalp. The Bara'a Hair Potion is made to clear it so
new hair can grow through."
Typography notes follow.

Design: Hook in Fraunces font, weight 500, espresso (#342008), large, centered. Diagrams
rendered as simple flat line illustrations, caramel (#9E6A3D) for the blocked buildup layer,
espresso-soft (#5C4D42) outline for the follicle and strand, minimal detail, generous white
space around them. Diagram labels in Hanken Grotesk font, weight 700, uppercase, small,
centered under each diagram. Subline in Fraunces italic font, weight 400, caramel-deep
(#7E5430), centered. Even margins, nothing crowded, easy to scan at a glance. The second
reference image is a FONT reference only, showing Fraunces and Hanken Grotesk letterforms; do
not place it in the ad, only copy the letterforms.

Constraints: Single image. The product bottle is the first reference image: copy it exactly,
unchanged, at its real proportions, including its label artwork and every word of label text
pixel-for-pixel as shown ("Bara'a", "HAIR POTION", "A Father's Secret", lavender illustration,
"100 ml / 3.38 fl oz."). Do not regenerate, redraw, restyle, or invent any label text on the
bottle. Diagram stays simple, two elements only. No logos beyond the product's own label. No
URLs. Natural undistorted proportions.

File name: 2_4x5_Baraa_SkepticalFirstTimer_SomethingElseBesidesHormones_MechanismDiagram_v2
```

## Revision note

v1 rendered with a distorted product label ("A Pather's Secret", "3,58 fl oz."). v2 fixed by
scaling the product down slightly and adding an explicit pixel-for-pixel label-text
constraint. Kept as the final/only saved version.
