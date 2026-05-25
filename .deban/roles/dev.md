---
role: dev
owner: Gerald
status: active
last-updated: 2026-05-24
---

# Development

## Scope
Owns the implementation inside `retro.html`: the Clouds element (palette + mode object +
ORDER entry), the `<link rel="manifest">` and icon `<link>`s that were never added, and
wiring the cache-busting tags into the *correct* HTML file.

## Decisions
| Date | Decision | Rationale | Linked roles |
|---|---|---|---|
| 2026-05-24 | Clouds added as `MODES.clouds` + `P.clouds` palette + inserted into `ORDER` after `water`. Sky→white ramp, scrolling fBm, `gmask` densifies the digit into a thick cloud, `PT.down` injects a puff. | Conforms to mode contract; the number is "embodied" as a dense cloud formation, matching the project thesis. | [[arch]] [[ux]] |
| 2026-05-24 | retro.html was missing `<link rel="manifest">` AND any icon link — add both. | PWA install never had a manifest reference at all; this, not just the start_url, is why install never worked. | [[devops]] |
| 2026-05-24 | Live controls panel. Each mode declares a `ctl[]` of slider specs; values live in `MODE.v` (seeded from defaults at boot, read each frame in `step`). 3 globals: GSIZE (re-rasterizes glyph), NCON (contrast, default 1.5), SPEED. | "Hone the variables" — exposes each element's signature constants without per-frame allocation. `re:'init'`/`re:'glyph'` flags re-derive cached state (sun rays/void depth → init; stone bevel/grain → recarve). | [[ux]] [[arch]] |
| 2026-05-24 | Global Speed routed through a new float clock `aT` (advances by SPEED/frame); time-based modes use `aT`, parity logic (sand `frame&1`) stays on integer `frame`. NCON applied only to Water/Stone/Toxic/Clouds. | Multiplying the integer `frame` would break parity-dependent sims. Fire/Sun/Void/Sand are already max-contrast (the digit IS the bright/dark/structural thing), so NCON there is a no-op by design. | [[arch]] |

## Dead Ends
<!-- APPEND ONLY. Never delete. -->
| Date | What was tried | Why it failed / was rejected |
|---|---|---|
| 2026-05-24 | First per-digit layout centered the number with PROPORTIONAL glyph widths. | Changing one digit re-centered the whole run, so "unchanged" digits landed on different pixels — their persisted state (Sand's accumulated fill) no longer aligned and they appeared to re-animate. Fixed with fixed-pitch slots (odometer layout). |
| 2026-05-24 | Void's per-digit vortex used radius `max(w,h)*0.9+8` around the digit centre. | At GSIZE 0.5 that radius (~digit height) reached across to the neighbouring digit and toward screen centre, swallowing the unchanged digit and pulling everything to the middle. Replaced with a tight bounding-BOX test per digit. |
| 2026-05-24 | `buildGlyph` keyed the numeral mask off the ALPHA channel (`d[i*4+3]>120`) after an opaque black `fillRect`. | Opaque fill = alpha 255 for every pixel → gmask flagged 100% of cells as numeral (proven via headless probe: 53680/53680). The WHOLE canvas rendered as the number, so no digit was ever visible in any of the 8 modes. PRE-EXISTING in the handoff, not introduced by the Clouds work. Fixed by keying off the red/luminance channel (`d[i*4]>120` → 19.6% = the actual "23"). |

## Lessons
- Masking white-on-black raster text: detect by a colour/luminance channel, NEVER alpha — an opaque background `fillRect` sets alpha to 255 for every pixel, so an alpha test selects the entire canvas. — from dead end on 2026-05-24
- For per-digit persistence (only the changed digit animates), digits must sit in position-stable fixed-pitch slots — any proportional/centered layout moves the "unchanged" digits and breaks the illusion. — from dead end on 2026-05-24
- A localized effect's radius must derive from the element's own extent, not a generous constant — otherwise it bleeds into neighbours. Prefer a bounding-box test for tight, per-element confinement. — from dead end on 2026-05-24

## Open Questions
- [ ] Where in `ORDER` does Clouds read best — after water (evaporation adjacency) or grouped with sun/void as "sky"? Defaulting to after-water; revisit on visual review. — owner: Gerald — since: 2026-05-24

## Assumptions
- Pillow or cairosvg is available to generate the PNG icons; if not, fall back to a canvas/SVG path. — status: untested — since: 2026-05-24

## Dependencies
Blocked by: [[arch]]
Feeds into: [[qa]] [[devops]]

## Session Log
- 2026-05-25 — Added ICE (frosted pixel digits; melt-on-change) and 7-SEG (hexagonal-bar LED readout — 7 identical bars, bloom halo, ghost segments, CRT flicker). Unified Ice+Toxic melt into a shared `meltSim` (drip → puddle just under the number → evaporate). Mobile rework: top bar with `+` (variables panel) and `i` (info panel: element blurb + live stats + build/version); element pills now two non-scrolling rows (grid cols = ceil(N/2)); floating cache badge hidden. PWA: added apple-mobile-web-app-title. Now 10 effects. All verified via headless-Chrome screenshots.
- 2026-05-24 — Refinements #3. Water→thin subtle dark-blue OUTLINE of the number + lilies clipped to interior + single ripple on change. Clouds→a cloud gathers to cover the WHOLE changed digit then dissipates (was a horizontal sweep). Stone→smooth blue-grey crystal with a facet seam (dropped Voronoi; palette → blue-grey), numbers simply embossed. Sun→STATIC corona at rest, flares only on change. Toxic→STATIC gloss at rest, only the changing digit animates. Verified via screenshots + programmatic static-frame check (Sun & Toxic identical 500ms apart). Token → 34e9c141.
- 2026-05-24 — Per-digit foundation + element redirection #2. buildGlyph now lays digits in FIXED-PITCH slots, fills dmap/odmap/DIG; setNum sets CHGD (changed positions). Fire→wood opaque in front + fire behind; Water→lilies on a dark-water halo; Stone→Voronoi cracked-granite + embossed numbers; Sand→per-digit fill, only changed digit refills, default pour slow=1; Sun→off-centre flares on change only; Void→vortex confined to changed digit's bbox; Toxic→black bg + glossy-green liquid digits that slough/drip under gravity on change (new palette 0=black,1..15). Verified per-digit (24→25 etc.) + every look via puppeteer-driven Chrome screenshots; 0 console errors. Tokens through 121857cb.
- 2026-05-24 — Element art-direction pass (user spec). Fire→charred-wood digits with flaming top edges (palette extended to 38: flame 0..31 + wood 32..37; flames retuned shorter so wood reads). Water→lily-pad clusters with blooms (own pad list, palette 30: blue/pad/bloom). Stone→one carved granite slab per digit, built from an offscreen height map (now ignores gmask & GSIZE). Sand→rising fill-the-mold, only on number change. Sun→expanding random flare rings + wobbly non-repeating drift. Void/Toxic→static until number change, then swallow old (embA snapshot) / resolve new / freeze. Default GSIZE 0.5. Mechanism: animate-on-change modes compare this.num vs NUM in onGlyph + run a tt/dur timer. Verified every state via puppeteer-driven Chrome screenshots (incl. number-change transitions), 0 console errors. Token → 2d7a45d3.
- 2026-05-24 — Added live controls panel (TUNE): 3 global sliders (size/contrast/speed) + per-element sliders. Verified via puppeteer-core driving real Chrome: panel opens, sliders swap per pill, size slider re-rasterizes glyph, 0 console errors. Token → d8c96488.
- 2026-05-24 — Shipped. Clouds added (P.clouds 14-entry sky→white ramp, MODES.clouds wind-scrolled fBm via SIN LUT, gmask densifies the digit, PT.down puff), inserted in ORDER after 'water'. manifest + apple-touch-icon links added to retro.html. Headless sim: 0 NaN, idx in [1,13], numeral region denser. VISUAL look + toxic-distinctness flagged for human eyeball.
- 2026-05-24 — Init. Specced Clouds + the missing manifest/icon links for the implementer.
