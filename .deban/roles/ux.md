---
role: ux
owner: Gerald
status: active
last-updated: 2026-05-24
---

# UX / Visual

## Scope
Owns the look: palette feel, the pill/HUD/caption styling, and placement of the new
cache-busting visual-version badge so it does not fight the existing chrome.

## Decisions
| Date | Decision | Rationale | Linked roles |
|---|---|---|---|
| 2026-05-24 | Clouds palette = small OKLCH ramp, muted sky-blue (low idx) → white cloud (high idx), kept to ~12–16 entries. Accent ~`#86c5ff`. Caption follows house style (names the algorithm). | Low entry count IS the aesthetic (per CLAUDE.md); a soft sky gradient distinguishes it from toxic green. | [[dev]] |
| 2026-05-24 | Cache-busting corner badge: keep but verify it does not occlude the bottom dock (pills + AUTO/quality buttons live there). If it overlaps on mobile, nudge it or accept it as a dev-only affordance. | The badge is a dev/confirmation tool; correctness of the bust matters more than its placement, but it must not block controls. | [[devops]] |

## Dead Ends
<!-- APPEND ONLY. Never delete. -->
| Date | What was tried | Why it failed / was rejected |
|---|---|---|

## Lessons

## Open Questions
- [ ] Badge bottom-right vs. folding the build token into the existing top-left HUD line instead — which is less intrusive? — owner: Gerald — since: 2026-05-24

## Assumptions
- The default cb-badge corner widget is acceptable for v1. — status: untested — since: 2026-05-24

## Dependencies
Blocked by:
Feeds into: [[dev]] [[devops]]

## Session Log
- 2026-05-24 — Panel now opens by DEFAULT (was collapsed behind TUNE; user reported "I don't see the sliders"). TUNE collapses it. Verified open-on-load at 390px (phone, 2-col) and 1280px (desktop, 3-col); all sliders visible. Lesson: a controls feature hidden behind an unlabelled toggle reads as "missing." Token → 6c21130d.
- 2026-05-24 — Controls panel UX: collapsible `#panel` inside the dock (above numbar, so number/pills stay reachable), toggled by a `TUNE` button in the top control row; 2-col auto-fit slider grid, mono labels with live value readouts, accent-coloured thumbs. Verified rendered.
- 2026-05-24 — Init. Set Clouds palette direction + flagged badge/dock collision risk.
