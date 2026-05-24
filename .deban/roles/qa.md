---
role: qa
owner: Gerald
status: active
last-updated: 2026-05-24
---

# Quality Assurance

## Scope
Owns the verification gate for v1. Nothing is "done" until these pass with observed output,
not assertion.

## Decisions
| Date | Decision | Rationale | Linked roles |
|---|---|---|---|
| 2026-05-24 | v1 gate = (1) `node --check` on the extracted inline script passes; (2) every asset referenced by retro.html AND every entry in the SW precache returns HTTP 200 from `python3 -m http.server 8000`; (3) the SW `install` `addAll` resolves (no atomic 404 reject); (4) all 8 pills activate without console errors and indices stay in palette range. | The original bug was exactly an `addAll` over nonexistent files — the 200-check directly prevents a regression. | [[devops]] [[dev]] |

## Dead Ends
<!-- APPEND ONLY. Never delete. -->
| Date | What was tried | Why it failed / was rejected |
|---|---|---|
| 2026-05-24 | Declared v1 "working" on the strength of the gate (assets 200, `node --check` OK, SW installs, tokens match). | All four passed while the app's CORE function — rendering the number — was completely broken (every cell flagged as glyph). Plumbing checks cannot see a broken product. The gate had no "do the digits actually appear?" step. Caught only when the user looked at it. |

## Lessons
- "It runs in a tab" and "the PWA works" are different claims with different tests — never let one stand in for the other. — from review on 2026-05-24
- A gate that checks only plumbing (assets load, code parses, SW installs) will green-light a fundamentally broken build. Always include an observe-the-rendered-output check of the product's primary behaviour — for a visual app, screenshot it and look. — from dead end on 2026-05-24

## Open Questions
- [ ] Headless sanity-check for Clouds (no NaN, idx within 0..palette.length-1) — worth a small node harness, or is the asset-200 + manual pill sweep enough for v1? — owner: Gerald — since: 2026-05-24

## Assumptions
- node is available for `--check`; python3 for the local server (both implied by CLAUDE.md's dev loop). — status: untested — since: 2026-05-24

## Dependencies
Blocked by: [[dev]] [[devops]]
Feeds into: [[pm]]

## Session Log
- 2026-05-24 — Gate PASS (independently re-run, not just agent-reported). node --check OK on extracted inline script; all served assets 200 incl. the 4 SW precache files; install addAll no longer rejects; token consistency retro.html==sw.js (032b7fb8); clouds in MODES+ORDER. Remaining: human visual review of Clouds + badge/dock overlap.
- 2026-05-24 — Init. Defined the four-part v1 verification gate.
