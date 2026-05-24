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

## Dead Ends
<!-- APPEND ONLY. Never delete. -->
| Date | What was tried | Why it failed / was rejected |
|---|---|---|
| 2026-05-24 | Trusting CLAUDE.md's "Status — works now" claim at face value. | It describes manifest.json, icons, and sibling prototypes that are NOT on disk, and a service worker that actually fails to install. The doc drifted from reality; verification beat the handoff. |

## Lessons
- A handoff doc is a claim, not evidence — diff it against `ls` and a real run before building on it. — from dead end on 2026-05-24

## Open Questions
<!-- Challenged-brief assumptions surfaced at init -->
- [ ] Does "working localhost v1" require a verified PWA install + offline reload, or is an in-tab demo enough? — owner: Gerald — since: 2026-05-24
- [ ] Will a new Clouds element read as visually distinct from the existing Toxic plasma, given both lean on the SIN LUT? Needs an eyeball check, not just "it runs." — owner: Gerald — since: 2026-05-24
- [ ] Should this directory become a git repo before more changes accumulate? (Currently untracked; no safety net for the agent's edits.) — owner: Gerald — since: 2026-05-24
- [ ] The dir is named `8-bit-5-elements` but ships 7 elements (soon 8). Is "5 elements" an aspirational constraint we're violating, or just a stale name? — owner: Gerald — since: 2026-05-24

## Assumptions
- Cache-busting + offline are in-scope for v1 (user invoked /cache-busting and chose the repair path). — status: validated — since: 2026-05-24
- The user will visually review v1 on localhost before any further work; perfect polish is not required, a clean working build is. — status: untested — since: 2026-05-24

## Dependencies
Blocked by: [[dev]] (Clouds), [[devops]] (PWA repair + cache-busting)
Feeds into: [[qa]] (verification gate)

## Session Log
- 2026-05-24 — v1 delivered + independently verified on localhost:8000. Awaiting user's visual review. Open: PWA-install-vs-tab definition, clouds aesthetic, git-init, the "5 elements" name (now 8).
- 2026-05-24 — Init. Reviewed real repo state, set v1 scope, challenged the handoff doc, dispatched implementer.
