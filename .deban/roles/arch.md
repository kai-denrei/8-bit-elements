---
role: arch
owner: Gerald
status: active
last-updated: 2026-05-24
---

# Architecture

## Scope
Owns the rendering model and the mode contract: the indexed framebuffer (`idx[]` →
`palette` → `ImageData` → nearest-neighbour `drawImage`), the per-frame `step(dt)`
discipline, and the shared sim buffers.

## Decisions
| Date | Decision | Rationale | Linked roles |
|---|---|---|---|
| 2026-05-24 | Keep indexed-framebuffer + nearest upscale; no WebGL. New element conforms to the existing mode contract. | The chunky look is the point; zero-build + trivial mobile perf. Re-litigating this was explicitly closed in CLAUDE.md. | [[dev]] |
| 2026-05-24 | Clouds = wind-scrolled fBm value-noise via the existing `SIN` LUT, NOT a new heavy noise generator. Stateless per-frame compute (like sun/void/toxic), numeral densifies via `gmask`, pointer adds a transient puff. | Reuses existing infrastructure (SIN LUT, palette-index pipeline), stays O(cells), no per-frame allocation. Distinguished from toxic by horizontal wind scroll + vertical sky gradient + thresholded soft edges. | [[dev]] |

## Dead Ends
<!-- APPEND ONLY. Never delete. -->
| Date | What was tried | Why it failed / was rejected |
|---|---|---|

## Lessons

## Open Questions
- [ ] Is stateless fBm enough for a convincing cloud drift, or does it need an advected density buffer (reuse `heat`)? Start stateless; promote to advected only if it reads flat. — owner: Gerald — since: 2026-05-24

## Assumptions
- A new element needs no new buffer — `idx` + transient reads of `gmask`/`PT` suffice for stateless noise. — status: untested — since: 2026-05-24

## Dependencies
Blocked by:
Feeds into: [[dev]]

## Session Log
- 2026-05-24 — Init. Confirmed architecture holds; specced Clouds within the mode contract.
