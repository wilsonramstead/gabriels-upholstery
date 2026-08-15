# Gabriel's Upholstery — demo site

Demo marketing site built by Wilson Innovations for **Gabriel's Upholstery** (auto,
marine & furniture upholstery), 2514 Aloha Pl, Holiday, FL 34691 · Pasco County.

- **Live:** https://wilsoninnovations.net/gabriels-upholstery/
- **Phone (GBP, used everywhere):** (727) 325-4311 → tel:+17273254311
- **Rating shown:** 4.7 (30 Google reviews)
- **Tier:** 2 (dark editorial showpiece) — wave 54, pick index 5
- **Fonts:** Staatliches (display) + Chivo (body) — approved pair, no upholstery sibling uses it
- **Palette:** matte black + graphite with a cool cyan-teal accent ("modern/EV interior" nod).
  Distinct from all upholstery siblings (revival oxblood, bjs saddle-tan, peggs burnt-orange,
  garth walnut/old-gold, tampa-bay, riez, etc.) and from this wave's tint siblings
  (magic violet, alley-cat acid-green).

## Photos — 100% the business's own Google Business Profile photos
All images fetched via Google Places API (New) place photos, attribution
"Gabriel's Upholstery LLC", re-encoded with PIL (progressive JPEG, ≤350 KB).
**No stock / Unsplash images were used**, so no global dedup grep or phash-vs-UNKNOWN-folder
comparison was required.

| file | source photo | content (visually verified vs alt) |
|------|--------------|-------------------------------------|
| hero-seat.jpg | GBP p01 | grey leather auto seat reupholstered (cropped to remove torn foam on neighbor seat) |
| marine-cream.jpg | GBP p02 | boat interior, cream marine vinyl seating |
| bench-twotone.jpg | GBP p06 | two-tone bench seat, oxblood vinyl + teal center stripe |
| marine-red.jpg | GBP p07 | boat deck, white seating with red accent trim |
| furniture-recliner.jpg | GBP p09 | cream leather recliner on the shop bench |
| dash-work.jpg | GBP p08 | Ford truck dashboard pulled apart, dash restoration in progress |
| marine-deck.jpg | GBP p04 | white/grey boat deck seating |
| shop-front.jpg | GBP p03 | storefront glass-door logo decal (cropped to the logo/phone; outdated posted schedule trimmed) |

Unused own-GBP photos: p00 (magenta neon logo — clashed with the cyan-teal palette), p05 (weak boat exterior).

## Content sourcing (no invented facts)
- **Services** taken from the business's own door/logo decal (Automotive, Marine, Furniture
  upholstery; fiber-optic starlight headliners; custom embroidery; repairs & restoration) plus
  the review evidence (dashboards, Lucid Air interior, repeat dealer repair work).
- **Reviews** are the real Google reviews, verbatim with only light normalization
  (capitalization/typo fixes), attributed first name + last initial. "Quality Auto Sales" kept
  as a genuine business (repeat auto-shop) reviewer. Aggregate rating 4.7 shown; each quoted
  review was itself a 5-star review.
- **Hours** are the current GBP hours (authoritative). The storefront photo's older posted
  schedule was cropped out to avoid a stale-hours contradiction.
- Owner **Gabriel** referenced factually only (no owner-personality section).
- Painted-phone check: the logo/door decal in the own photos shows (727) 325-4311 = GBP. No
  conflicting numbers. Shipped GBP-only.

## Build / deploy
- Mobile header standard (call CTA flush right, icon-only ≤600px). No bottom call bar.
- `noindex` + DEMO comment; footer "Website by Wilson Innovations"; og: absolute URLs +
  og:image (hero); AutoRepair JSON-LD with per-day hours and 4.7/30 aggregateRating.
- Verified with puppeteer-core + Edge at 390 / 1366 / 1440 px: zero horizontal overflow;
  full hero stack visible with no scroll at 1440×900 and 1366×768; mobile first viewport shows
  headline + sub + CTAs + trust chip.
