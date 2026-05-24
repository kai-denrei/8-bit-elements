---
project: 8-Bit Elements
created: 2026-05-24
status: active
mode: solo
stale_threshold_days: 30
---

# 8-Bit Elements — Index

## Brief
Single-file, zero-build browser toy that renders classical "elements" (fire, water,
stone, sand, sun, void, toxic — and now **clouds**) as *real* 8-bit-style cellular/raster
simulations on a small indexed framebuffer with a limited palette, nearest-neighbour
upscaled. Every element is a period-correct algorithm, not a CSS filter over smooth
graphics. Any element renders an arbitrary number, and the number is *embodied* in that
element's medium (heat source, ripple emitter, carved stone, sand-catcher, glowing disc,
swallowed silhouette, denser cloud). Mobile-first, PWA-installable, offline-cached.

## Active Roles
- [[pm]] — owner: Gerald
- [[arch]] — owner: Gerald
- [[dev]] — owner: Gerald
- [[ux]] — owner: Gerald
- [[qa]] — owner: Gerald
- [[devops]] — owner: Gerald

## Key Decisions
- 2026-05-24 — v1 scope = repair the broken PWA/offline layer + add a **Clouds** element +
  install cache-busting with visual versioning, all verified running on localhost. (see [[pm]], [[devops]], [[dev]])
- 2026-05-24 — Keep the indexed-framebuffer + nearest-upscale architecture; no WebGL.
  Clouds implemented as a wind-scrolled fBm value-noise field via the existing SIN LUT,
  with a vertical sky gradient and numeral densification. (see [[arch]], [[dev]])

## Open Questions (cross-role)
- Does "working localhost v1" require verified PWA install + offline, or just the in-tab
  demo? Currently treated as: requires both (cache-busting + PWA were explicitly in scope). — [[pm]]
- Will the cache-busting corner badge collide with the bottom dock UI on mobile? — [[ux]] / [[devops]]
