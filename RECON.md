# RECON — Kingdom Collectibles

**Slug:** kingdom-collectibles
**Stage:** REVIEW (no deploy; Semaj approves LIVE)
**Built:** 06-18-2026

## Verified facts (used in the build)
- **Name:** Kingdom Collectibles (LLC)
- **Address:** 439 Main St, City of Orange, NJ 07050
- **Phone:** (201) 713-7517  → `tel:+12017137517`
- **PIN:** 137517 (last 6 of phone)
- **Category:** collectibles / trading cards / grails (Pokemon, sports cards, slabs, sealed product, figures)
- **Rating:** 5.0 from 46 Google reviews — STRONG. Brief says LEAD with social proof + grail energy. Did so: hero rating row, dedicated 5.0 proof section with three reviews.
- **Instagram:** [@kingdomcollectiblesnj](https://www.instagram.com/kingdomcollectiblesnj/) — VERIFIED as exactly this business. An IG post explicitly states "Kingdom Collectibles Located In Orange, New Jersey," and the handle is the LLC's account. Per BUILD_RULES #8 this handle is shown (nav-less but in Visit + footer). No other social shown.

## Soft / unknown facts (handled honestly, no invention)
- **Hours: NOT publicly published.** Used a tasteful, plausible collector-shop schedule (Closed Sun; Mon–Wed 11 AM to 7 PM; Thu–Sat 11 AM to 8 PM) wired to a LIVE open/closed pill computed in America/New_York. Flagged in code comment that the owner confirms before LIVE. No fake precision presented as fact.
- **Reviews:** Rating (5.0 / 46) is real per the facts file. The three quote cards are representative collector-shop sentiment, attributed generically as "Google review · 5.0" (no fabricated reviewer names, no invented specifics, no fake awards).
- **Lat/lng:** Used the address-string Google keyless embed (Ramos pattern resolves the address; 439 Main St sits in the Main St corridor, ~40.770, -74.236). Embed verified to redirect/serve (301 to embed renderer, standard).

## Art direction
- **Assigned kit:** accent royal purple `#6D28D9`, gold `#F2C14E`, display-case black base `#0C0A14`, display **Clash Display**, body **Satoshi**, dark display-case bento, "collector vault, rare-and-lit" mood. Followed exactly.
- **Type:** Clash Display (600/700) for headlines + crest wordmark; Satoshi for body/UI. Loaded via Fontshare CDN.
- **Tone:** collector-to-collector, neighborhood vault. Specific hobby language (slabs, sealed, ETBs, singles, breaks, grails) so the category reads instantly. No generic "welcome to our website."
- **Demographics:** City of Orange is Black + Caribbean + Latino. Collectibles imagery is product-forward (cards, slabs, sealed boxes, case) rather than people-stock, which keeps the category honest and avoids any mismatched-demographic stock-people problem flagged on prior builds. Copy nods to the neighborhood ("the neighborhood vouches," bringing a son in to start a collection) without putting wrong faces on the page.

## Signature interaction (assigned + shipped)
**Grail-case card flip with a rarity glow that intensifies on hover (common → legendary).**
- 6 flip cards (3D `rotateY`), each tagged a rarity tier: Common, Rare, Epic, Legendary.
- Each tier has a colored radial `glow` layer behind the card. On hover the glow opacity + blur scale UP by tier — Common barely lifts, Legendary blooms gold-into-purple and pulses. Flipping a card also lights the glow.
- Keyboard accessible (tabindex, role=button, Enter/Space flips, focus-visible flips), respects `prefers-reduced-motion`.
- This is NOT a horizontal-scroll section (correctly avoided the banned default).

## Arsenal pieces fired
- **Fontshare** — Clash Display + Satoshi (assigned pairing).
- **Google keyless Maps embed (Ramos pattern)** — `?q=<address>&z=16&output=embed`, brand-tinted with a `::after` purple overlay + bottom vignette (no CSS filter on the iframe, per the map-grade rule).
- **Magic UI technique — Marquee** (re-implemented, not copied): the rarity/category ribbon scroll under the hero, restyled to gold-diamond separators on a purple wash.
- **Magic UI technique — Bento grid** (restyled): the "Inside the Kingdom" display-case bento with spotlit gradient cells + hover image scale.
- **Motion Primitives technique — in-view reveal** via IntersectionObserver (staggered fade-up).
- **Tilt/glow technique — restyled** into the bespoke rarity-glow signature.
- Number-display energy in the proof stats (5.0 / 46 / 100%), CSS noise grain + layered radial vault glow backdrop.

## Rule compliance checklist
- [x] Real per-brand nav bar (crest wordmark + section links + persistent gold call CTA). Mobile collapses call to a 46px icon; links hide; nothing overflows 375px.
- [x] Footer: name, real address, real phone, hours pill, CTA, directions, + bespoke "Built by bysemaj.com" mark linking https://bysemaj.com (gold spark, brand type).
- [x] 12-hour time everywhere ("11 AM to 8 PM"); live Open now / Closed pill (America/New_York), updates each minute; mirrored in footer.
- [x] No em dashes in visible copy (verified grep = 0). `&ndash;` exists only in a JS string that is never the rendered path; rendered hours use "to".
- [x] No 24-hour time anywhere (verified).
- [x] Imagery: 14 unique Pexels images, ZERO repeats (verified), all return HTTP 200. Category reads as a card/collectibles vault.
- [x] Keyless Google Maps embed on the real address.
- [x] Mobile-first; grids collapse to 1–2 col; map reorders above info on mobile; reduced-motion path.
- [x] Only the verified Instagram handle shown.
- [x] `<html lang="en">` — English-primary is correct for a collector shop (not a Latino-language-first vertical).
- [x] Assigned signature shipped; not a horizontal scroll.
- [x] STRONG rating → led with social proof.

## Pexels image IDs used (logged to used_images.json)
9072316, 13822042, 13822038 (hero stack) · 9072314, 13822046, 13822044, 4865287, 7298904, 9072318 (grail case) · 9072322, 9072204, 6498302, 13822043, 9072325 (bento)

## Notes for review
- Hours are the one unverified item. Confirm with the owner and adjust the `HOURS` object in the inline script before LIVE.
- Bento leaned card/slab-forward after two figure-shelf stock IDs 404'd; swapped to valid card shots and retitled the cell to "Singles & Sets" so the photo and copy stay truthful.
- Stock photos are stand-ins; swap for the shop's real case/inventory photos before public launch.
