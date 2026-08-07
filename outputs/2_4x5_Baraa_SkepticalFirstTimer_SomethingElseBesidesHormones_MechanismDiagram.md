# Ad 2 — Mechanism Diagram

| product | persona | angle | format | hook | subline | diagram-left | diagram-right |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Hair Potion | skeptical-first-timer (solution-aware, overwhelmed by a flooded market) | something-else-besides-hormones | Scalp cross-section mechanism diagram: hook top, two labeled follicle diagrams (blocked vs clear) as inline SVG, product badge + subline bottom, deep caramel background | "Every postpartum hair product treats the same wrong cause." | "Confinement traps buildup on the scalp. The Bara'a Hair Potion is made to clear it so new hair can grow through." | "Congested" | "Clear" |

**Method (2026-08-07, superseding the original):** real HTML/CSS composition (SVG line-art
diagram + real product photo), screenshotted with Playwright at 1640x2050 (4:5). Product:
`inputs/media/product_cutout_transparent.png` (background removed from the client's actual
bottle photo). Fonts: real Fraunces + Hanken Grotesk via Google Fonts.
**Source:** `inputs/media/brand/ad_html/2_diagram.html`

## Why this replaced the original

See `1_..._ChecklistComparison.md` for the full explanation: the original batch was generated
whole-cloth by Nano Banana Pro on an outdated Shopify product photo (wrapped label, not the
client's real bottle), and the model repaints rather than composites the product, which also
caused label distortions ("A Pather's Secret," "3,58 fl oz."). This ad was rebuilt as a real
composite on the client's actual photo, with a deep caramel background and full-bleed diagram
to read as a distinct concept from the rest of the batch, not just a text-block swap.

## Revision history

- v1 (Nano Banana Pro): distorted product label text.
- v2 (Nano Banana Pro): fixed label, still on the wrong bottle photo and still a repaint.
- **v3 (current): rebuilt as a real HTML/CSS composite on the client's actual product photo.**
