# 8-Bit Elements — Handoff

Single-file browser toy. Represent classical "elements" (fire, water, stone, sand, sun, void, toxic) as **real 8-bit-style cellular/raster simulations**, and let any of them **render an arbitrary number**. No build step, no dependencies, mobile-first, PWA-installable.

The defining constraint: don't fake "retro" with a filter over smooth graphics. Simulate on a **small indexed framebuffer** with a **limited palette**, then nearest-neighbour upscale. Every element is a period-correct algorithm.

---

## Status — works now

`retro.html` is complete and runs. Seven elements, switchable via bottom pills. A number input (type / ±step / auto-countdown) drives every element. Adaptive quality, pause, CRT scanline toggle. Offline-cached via `sw.js`.

Element → algorithm:
- **Fire** — Doom fire (heat buffer, cool-from-below + random horizontal drift). Numeral reseeded white-hot each frame → flames rise off the digits. Tap = torch.
- **Stone** — emboss/bevel shader from the glyph mask (diagonal height diff → lit/shadow rim) over hashed granite grain. Value change → 4×4 Bayer-dither dissolve (15→14).
- **Water** — two-buffer height-field ripple, shaded by horizontal slope. Numeral oscillates → concentric rings. Tap = drop.
- **Sand** — falling-sand automaton; numeral is solid rock that catches grains, floor drains overflow.
- **Sun** — static radial+ray index pattern, animated by palette cycling (index offset, no pixel moves). Numeral forced bright.
- **Void** — demoscene tunnel (polar coords, depth ∝ 1/r), palette-cycled inward. Numeral = punched-out silhouette.
- **Toxic** — plasma (summed sines via LUT), palette-cycled green. Numeral burns hotter.

---

## Run / dev loop

No build. Edit `retro.html`, reload.

```sh
# SW + PWA + getImageData need a real origin (not file://)
python3 -m http.server 8000      # then open http://localhost:8000/retro.html
```

`file://` works for everything except the service worker (registration silently no-ops — fine for iterating).

---

## Files

- `retro.html` — the whole app (HTML + CSS + inline IIFE `<script>`). **All work happens here.**
- `manifest.json` — PWA manifest. ⚠️ `start_url` still points at `elements.html` (a sibling earlier prototype). Change to `./retro.html` to make this the installed launch screen.
- `sw.js` — cache-first service worker. Caches the prototypes too; bump `CACHE` (`elements-vN`) on any asset change or clients keep stale files.
- `icon-192.png`, `icon-512.png` — PWA icons.
- Siblings `elements.html`, `numerals.html` — earlier routes (smooth particles; top-down SDF). **Not part of this project**; ignore unless porting an idea.

---

## Architecture (sections of `retro.html`, in source order)

1. **Display + framebuffer** — `cv`/`ctx` = full-res display canvas; `lc`/`lctx` = low-res framebuffer canvas; `W,H,DPR` display dims; `PW,PH` framebuffer dims; `img` = the framebuffer `ImageData`. `TILES={LOW:96,MED:132,HIGH:176}` sets `PW`; `PH` derived from aspect.
2. **Sim buffers** — reallocated in `alloc()`, all length `PW*PH`: `heat`(U8), `curW`/`prevW`(F32), `mat`(U8), `base`(I16), `gmask`(U8), `idx`(U8), `embA`/`embB`(U8). Modes use whichever they need.
3. **`resize()`** — recompute `PW/PH` from `tier`, `alloc()`, `buildGlyph(NUM)`, `MODE.init()`. Called on load, viewport resize, and tier change.
4. **OKLCH + palettes** — `oklch(L,C,h)→[r,g,b]`; `pal(stops,n)` builds an `n`-entry ramp from `[pos,L,C,h]` stops; `cyc()` builds wrap-around palettes for cycling; `sandPal()`. All palettes live in the `P` object.
5. **`SIN` LUT** — 2048-entry sine table for plasma.
6. **`buildGlyph(str)`** — rasterizes the number (Impact stencil) into a `PW×PH` offscreen, fills `gmask` (1 inside digit), then calls `MODE.onGlyph?()`.
7. **`flush()`** — the renderer: `idx[i] → palette[idx[i]] → img.data`, `putImageData`, then `drawImage(lc, …, W,H)` with `imageSmoothingEnabled=false`. **Every mode's `step()` must leave final palette indices in `idx`; `flush()` does the rest.**
8. **`MODES`** + `ORDER` — the elements (see contract below).
9. **`activate(id)`**, **`loop(now)`** (adaptive tier via `ema`/`setTier`, `qualLock`), number control (`setNum`, auto-countdown), input (`PT` pointer in framebuffer coords via `setPt`), UI wiring, SW register, boot.

### Per-frame data flow
```
loop(): frame++  →  MODE.step(dt)        # advance sim, write indices into idx[]
                 →  flush()              # idx → palette → ImageData → upscaled drawImage
```

---

## Mode interface (the contract)

A mode is a plain object in `MODES`. Required: `label`, `accent` (hex, used by pill + caption), `palette` (a `P.*` array), `blurb` (caption HTML), `init()`, `step(dt)`. Optional: `onGlyph()`, `pointer()`, plus any mode-private fields.

```js
fire: {
  label:'Fire', accent:'#ff7a1a', palette:P.fire,
  blurb:'…caption HTML (bold tags ok)…',
  init(){ heat.fill(0); },          // allocate/clear this mode's buffer(s)
  onGlyph(){ /* gmask changed (number/resize) — rebuild derived state */ },
  step(dt){
    /* advance the sim using PW,PH,frame,gmask,PT,… */
    /* MUST end with final palette indices in idx[] */
    idx.set(heat);                  // fire: heat values ARE palette indices
  },
  pointer(){ /* optional; read PT.{x,y,down} in framebuffer coords */ },
}
```

Invariants `step()` must respect:
- Write **every** cell of `idx` (or `idx.set(...)`), values in `0..palette.length-1`. `flush()` guards with `||pl[0]` but don't rely on it.
- Read pointer from `PT` (framebuffer coords, already mapped from display). `PT.down` is current press state.
- `gmask[i]===1` marks numeral cells. That's the only number hook — use it as source / obstacle / mask / silhouette as fits the element.
- Don't allocate per-frame. Buffers are module-scope and reused; clear in `init()`.

### Adding an element
1. Add a palette to `P` (use `pal()` or `cyc()`; keep entry counts small — that's the look).
2. Add the mode object to `MODES`.
3. Add its key to `ORDER` (controls pill order).
That's it — pills, captions, adaptive quality, number-drive, and rendering are automatic.

---

## Constraints / invariants

- **Vanilla.** Plain HTML/CSS/JS, ES, single file, no bundler, no imports, no npm.
- **Canvas 2D only.** No WebGL (deliberate — see decisions).
- **No `localStorage`/`sessionStorage`** (was an artifact-sandbox rule; also just not needed). State lives in JS.
- **No `shadowBlur`, no per-frame allocation.** Everything is O(cells) typed-array work.
- Mobile-first; respect `env(safe-area-inset-*)`; pointer events (not mouse/touch split).
- Adaptive quality changes **pixel size** (`PW`), not entity counts: LOW 96 → HIGH 176, auto-tuned by frame-time `ema`. Manual override cycles via the AUTO button (`qualLock`).

---

## Decisions & dead ends (don't re-litigate without reason)

- **Indexed framebuffer + nearest upscale**, not WebGL/shaders. Keeps zero-build + trivial mobile perf; the chunky look is the point.
- **Palette cycling = index offset before lookup** (`(base[i]+frame*spd)%PAL`), not rotating the LUT array. Same visual, simpler.
- **Fire is sourced from the glyph only** (no full ground row) — gives the "burning sign" look. A ground-ember row is a *feature option*, not a bug.
- **Stone morph = Bayer dissolve**, deliberately not the SDF crossfade used in the `numerals.html` prototype — the dither cut reads more 8-bit.
- **Upscale stretches to fill** (non-integer `W/PW`) → slightly uneven pixels. Integer-snap is backlogged, not done.
- `base` is reused by both `sun` and `void` (only one is active at a time); fine, but don't assume it persists across `activate()`.

---

## Backlog (ranked)

1. **Integer pixel scaling.** In `flush()`, compute `s=Math.max(1,Math.floor(Math.min(W/PW,H/PH)))`, center with letterbox (clear margins to bg). Perfect square pixels; biggest visual-fidelity win.
2. **Point `manifest.json` `start_url` at `./retro.html`** (or split a `retro.webmanifest`) so install launches this, not the old prototype.
3. **Fire polish:** optional ground-ember row + wind gust on drag (and `deviceorientation` tilt → horizontal bias in the drift term).
4. **New elements:** Lightning (recursive midpoint-displacement bolt rasterized into `idx`, striking the numeral); Ice (cellular/diffusion-limited accretion seeded on `gmask`); Air (scrolling dithered flow). Each is one `MODES` entry.
5. **Smoother number transitions** for fire/water/sand (currently the `gmask` swap is instant; the sims absorb it organically, but an eased reveal is possible).
6. **Palette/inspector dev panel** (live OKLCH stop editing) — useful given the palette-driven aesthetic.
7. Perf guard: gate `toxic` plasma resolution / precompute `sun`/`void` `base` per tier if low-end devices dip.

---

## Testing

No framework. Two cheap checks before shipping a change:

```sh
# 1. syntax-check the inline script
python3 - <<'PY'
import re; s=open('retro.html').read()
open('/tmp/r.js','w').write(re.search(r'<script>(.*)</script>', s, re.S).group(1))
PY
node --check /tmp/r.js

# 2. headless sim sanity: copy a sim's core loop into a small node script and
#    assert: values stay in palette range, no NaN, expected behaviour
#    (fire decays upward; water is bounded/NaN-free; sand drains through floor).
```

Browser smoke test: load, cycle all seven pills, type a multi-digit number, hit COUNT↓, toggle CRT, drag on the canvas per element. Watch the HUD fps/tier readout on a real phone.

---

## Gotchas

- `buildGlyph()` calls `MODE.onGlyph?()`; `resize()` calls `buildGlyph()` **then** `MODE.init()`. So `onGlyph` fires before `init` on a resize — guard mode-private state (stone does this via its `carved` string check).
- Negative arguments to plasma sine indices are masked with `&(SINN-1)` — JS bitwise-on-negative still yields a valid 0..2047 index; keep the mask if you touch it.
- `curW`/`prevW` are swapped by reassigning the module `let` bindings inside `water.step()`. `alloc()` replaces them on resize — don't cache references across frames.
- Keep palette entry counts low. Bumping them toward smooth gradients quietly kills the aesthetic.
