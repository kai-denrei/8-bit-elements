---
role: devops
owner: Gerald
status: active
last-updated: 2026-05-24
---

# DevOps / Delivery

## Scope
Owns the service worker, the PWA manifest, icon assets, the cache-busting toolkit install,
and the local serving story.

## Decisions
| Date | Decision | Rationale | Linked roles |
|---|---|---|---|
| 2026-05-24 | Rewrite sw.js to the token-keyed pattern: `CACHE = elements-${CB_TOKEN}`, precache ONLY files that exist, delete non-matching caches on activate, navigation fallback → `./retro.html` (not the nonexistent `./elements.html`). | The current SW does `addAll` over 4 missing files → atomic reject → install fails → no offline at all. | [[qa]] |
| 2026-05-24 | Create manifest.json with `start_url: ./retro.html`, `scope: ./`, real 192/512 icons. Drop the dead sibling references entirely. | manifest.json didn't exist; CLAUDE.md's "point start_url at retro.html" backlog item was moot because there was no manifest to point. | [[dev]] |
| 2026-05-24 | Install cache-busting via the skill's install.sh (`--webp`), then RECONCILE paths for a flat project served from root. | The skill assumes `public/` is served at web root (Vite/Next). Here `python3 -m http.server` serves the project dir, so `/cb-badge.js` and `/cb-shapes/*` must actually resolve — verify with a 200, fix paths if not. | [[qa]] |
| 2026-05-24 | Publish to GitHub Pages from a PUBLIC repo (`kai-denrei/8-bit-elements`, main/root). Add an `index.html` redirect → `./retro.html`; make the badge favicon + `cb-badge.js` refs RELATIVE (`./cb-…`). | Pages serves a project repo from sub-path `/8-bit-elements/`, where absolute `/cb-…` URLs 404. The badge derives its shape prefix from the favicon `<link>`, so fixing that link sufficed. Verified live: every asset 200. Public repo because free Pages requires it. | [[pm]] [[qa]] |

## Dead Ends
<!-- APPEND ONLY. Never delete. -->
| Date | What was tried | Why it failed / was rejected |
|---|---|---|
| 2026-05-24 | Original sw.js: `caches.open(CACHE).then(c => c.addAll(ASSETS))` with ASSETS = [elements.html, numerals.html, retro.html, manifest.json, icon-192, icon-512]. | `addAll` is atomic; 4 of the 6 assets 404 → the whole install promise rejects → the SW never installs → zero offline caching despite looking "done." Replaced with token-keyed precache of only-existing files. |

## Lessons
- `cache.addAll()` is all-or-nothing: one 404 kills the entire install. Precache only assets you have verified return 200. — from dead end on 2026-05-24
- Cache-busting tooling that assumes `public/`-at-web-root silently misfingerprints a flat static project — confirm the emitted asset paths actually load before trusting the bust. — from decision on 2026-05-24
- On GitHub Pages (project repo served from `/<repo>/`), absolute `/asset` URLs 404 — keep same-origin asset refs RELATIVE (`./asset`) so the site is portable to any sub-path. — from decision on 2026-05-24

## Open Questions
- [x] Does install.sh auto-patch `retro.html`, or only a conventional `index.html`? — RESOLVED 2026-05-24: it found no index.html and did NOT patch retro.html; the meta/badge/favicon tags were hand-injected into retro.html's `<head>`. Also: cairosvg/libcairo absent → the cb favicon fell back to SVG (`/cb-shapes/NN.svg`, image/svg+xml); the PWA icons are still real PNGs.
- [x] Add a minimal `index.html` redirect so the bare root URL works? — RESOLVED 2026-05-24: added for the Pages deploy; `/` redirects to `./retro.html`, verified 200 live.

## Assumptions
- A token-keyed SW + `no-cache` HTML headers are sufficient for v1; full CDN header config is out of scope (localhost only). — status: validated — since: 2026-05-24

## Dependencies
Blocked by:
Feeds into: [[qa]] [[dev]]

## Session Log
- 2026-05-24 — Published to GitHub Pages: https://kai-denrei.github.io/8-bit-elements/ (public repo, main/root). Added index.html redirect; made badge/favicon refs relative for the sub-path. Live-verified all assets 200 (retro.html, manifest, icons, sw.js, cb-badge.js, cb-shapes).
- 2026-05-24 — Shipped + verified. SW token-keyed (CACHE=elements-032b7fb8), precaches only the 4 existing files (all 200). Cache-busting installed; badge assets moved public/→root so leading-slash refs resolve under http.server. bust.sh extended to rewrite the token in ./sw.js. install.sh did NOT patch retro.html (no index.html) — tags hand-injected.
- 2026-05-24 — Init. Specced SW rewrite, manifest, icons, and the cache-busting path-reconciliation gotcha.
