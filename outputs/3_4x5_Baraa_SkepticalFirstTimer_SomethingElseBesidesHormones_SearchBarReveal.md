# Ad 3 — Search Bar Reveal

| product | persona | angle | format | search-query | subline | trust-line |
| --- | --- | --- | --- | --- | --- | --- |
| Hair Potion | skeptical-first-timer (solution-aware, overwhelmed by a flooded market) | something-else-besides-hormones | Faux phone search bar: search query top, product as the "top result" center, subline + trust line bottom | "postpartum hair oil that actually works" | "The Bara'a Hair Potion clears the one cause hormones can't reach: a congested scalp during confinement." | "4.8 stars, 146 reviews, 90 day guarantee" |

**Model:** Higgsfield Nano Banana Pro (`nano_banana_pro`) · 2K · 4:5
**References:** `inputs/media/product_cutout_front.png` (product), `inputs/media/brand/type_sheet.png` (font, marked FONT reference only)

## Prompt used (final — first attempt rendered clean, no revision needed)

```
Task: Create 1 2K, 4:5 static image ad.

Composition: Solid cream background (#F8F5EC). Top 8%: a minimal phone status bar suggestion
(time, signal icons). Just below, total top 30%: a rounded white search bar block with a
magnifying glass icon on the left and the search query text inside it, soft shadow, like a
real phone search app. Middle 34%: the Bara'a Hair Potion bottle (reference product image)
centered upright with a soft drop shadow, appearing as the top search result card. Bottom 28%:
subline and a small trust line beneath the product.

Text:
Search query (inside the search bar, lowercase, like a real typed search): "postpartum hair
oil that actually works"
Subline: "The Bara'a Hair Potion clears the one cause hormones can't reach: a congested scalp
during confinement."
Trust line: "4.8 stars, 146 reviews, 90 day guarantee"
Typography notes follow.

Design: Search query in Hanken Grotesk font, weight 400, espresso-soft (#5C4D42), left-aligned
inside the white search bar with a thin caramel (#9E6A3D) border and rounded corners. Subline
in Fraunces font, weight 500, espresso (#342008), centered, medium-large. Trust line in Hanken
Grotesk font, weight 700, uppercase, small, caramel (#9E6A3D), centered, letter-spaced.
Generous even margins, nothing crowded. The second reference image is a FONT reference only,
showing Fraunces and Hanken Grotesk letterforms; do not place it in the ad, only copy the
letterforms.

Constraints: Single image. Do not regenerate, redraw, or modify the product bottle or its
label, place it as is from the reference image. Keep the search bar realistic and simple, one
query only. No real app logos or brand names besides Bara'a. No URLs.

File name: 3_4x5_Baraa_SkepticalFirstTimer_SomethingElseBesidesHormones_SearchBarReveal
```
