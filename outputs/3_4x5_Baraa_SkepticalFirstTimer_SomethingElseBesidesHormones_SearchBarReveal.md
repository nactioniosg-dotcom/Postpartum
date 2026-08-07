# Ad 3 — Search Bar Reveal

| product | persona | angle | format | search-query | subline | trust-line |
| --- | --- | --- | --- | --- | --- | --- |
| Hair Potion | skeptical-first-timer (solution-aware, overwhelmed by a flooded market) | something-else-besides-hormones | Real phone-frame mockup (rounded device frame on a dark blurred backdrop): search bar top, product as the "top result" center, subline + trust line bottom | "postpartum hair oil that actually works" | "The Bara'a Hair Potion clears the one cause hormones can't reach: a congested scalp during confinement." | "4.8 stars · 146 reviews · 90 day guarantee" |

**Method (2026-08-07, superseding the original):** real HTML/CSS composition — an actual
rounded phone-frame div staged on a dark blurred background, not a flat AI-drawn phone UI —
screenshotted with Playwright at 1640x2050 (4:5). Product: real bottle photo, background
removed. Fonts: real Fraunces + Hanken Grotesk.
**Source:** `inputs/media/brand/ad_html/3_searchbar.html`

## Why this replaced the original

See `1_..._ChecklistComparison.md` for the full explanation. This was the one ad in the
original batch whose product label rendered correctly on the first Nano Banana Pro attempt,
but it was still built on the wrong (Shopify) bottle photo and was still a repaint rather than
a true composite. Rebuilt on the client's real photo, staged inside an actual phone-frame
device against a dark backdrop for a genuinely different look from the rest of the batch.

## Revision history

- v1 (Nano Banana Pro): label rendered correctly, but on the wrong bottle photo.
- **v2 (current): rebuilt as a real HTML/CSS composite on the client's actual product photo.**
