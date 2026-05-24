---
role: pm
owner: Gerald
status: active
last-updated: 2026-05-24
---

# Product / Project Management

## Scope
Owns v1 scope, sequencing, and the definition of "done." Arbiter of what ships in the
working-localhost-v1 milestone versus what stays in the backlog.

## Decisions
| Date | Decision | Rationale | Linked roles |
|---|---|---|---|
| 2026-05-24 | v1 = (a) repair broken PWA/offline layer, (b) add a Clouds element, (c) install cache-busting + visual versioning, (d) verify on localhost. | User selected "Repair & harden + add Clouds" over cache-busting-only or repair-only. The PWA layer is genuinely broken, so "harden" is not cosmetic. | [[dev]] [[devops]] [[qa]] |
| 2026-05-24 | Implementation delegated to a single dispatched agent with a verification gate, not hand-coded in the orchestration session. | User explicitly asked to "dispatch a pm agent to implement until a working localhost v1." | [[dev]] [[qa]] |
| 2026-05-24 | v1 accepted as **satisfactory** and published to GitHub Pages (`kai-denrei/8-bit-elements`, served from main/root). | User iterated through several rounds of element redesign and signed off. Public repo chosen because free GitHub Pages requires it. | [[devops]] |

## Dead Ends
<!-- APPEND ONLY. Never delete. -->
| Date | What was tried | Why it failed / was rejected |
|---|---|---|
| 2026-05-24 | Trusting CLAUDE.md's "Status — works now" claim at face value. | It describes manifest.json, icons, and sibling prototypes that are NOT on disk, and a service worker that actually fails to install. The doc drifted from reality; verification beat the handoff. |

## Lessons
- A handoff doc is a claim, not evidence — diff it against `ls` and a real run before building on it. — from dead end on 2026-05-24

## Open Questions
<!-- Challenged-brief assumptions surfaced at init -->
- [x] "working localhost v1" definition — RESOLVED 2026-05-24: shipped AND deployed; PWA install/offline verified live (all assets 200 on Pages). In-tab and PWA both work.
- [x] Clouds vs Toxic distinctness — RESOLVED 2026-05-24: both redesigned — Clouds = cloud banks gathering over the changed digit; Toxic = black-bg liquid that drips. No longer related.
- [x] git repo? — RESOLVED 2026-05-24: repo created + pushed (`kai-denrei/8-bit-elements`).
- [x] "5 elements" name — RESOLVED 2026-05-24: repo named `8-bit-elements` (dropped the stale "5"); local dir is still `8-bit-5-elements`.

## Assumptions
- Cache-busting + offline are in-scope for v1 (user invoked /cache-busting and chose the repair path). — status: validated — since: 2026-05-24
- The user will visually review v1 on localhost before any further work; perfect polish is not required, a clean working build is. — status: untested — since: 2026-05-24

## Dependencies
Blocked by: [[dev]] (Clouds), [[devops]] (PWA repair + cache-busting)
Feeds into: [[qa]] (verification gate)

## Session Log
- 2026-05-24 — v1 accepted ("satisfactory") and published to GitHub Pages: https://kai-denrei.github.io/8-bit-elements/ — all four init open questions now resolved.
- 2026-05-24 — v1 delivered + independently verified on localhost:8000. Awaiting user's visual review. Open: PWA-install-vs-tab definition, clouds aesthetic, git-init, the "5 elements" name (now 8).
- 2026-05-24 — Init. Reviewed real repo state, set v1 scope, challenged the handoff doc, dispatched implementer.
