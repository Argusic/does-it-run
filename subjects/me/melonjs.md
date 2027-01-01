# melonJS

**Verdict: runs.** Argusic Score 67.9 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/melonjs/melonJS, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/melonjs

## Pinned environment

- Project commit: `88402bc76f70b6ae1324512414ee132148d63fa8`
- Test commit: `88402bc76f70b6ae1324512414ee132148d63fa8`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 3; wall time 10.1 to 87.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | timeout | none | n/a | 87.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/1e0f17fe-6fe3-40ac-a436-0d79e63ad242) |
| 2 | fail | 35.71 | 3 | 28.7 | 7 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/3f185778-0859-4add-a337-ed0abee71e83) |
| 3 | pass | 100 | 12 | 10.1 | 7 | 7 | standard | reviewed on 2026-12-25 | [run](https://argusic.com/run/e980e2d8-1177-40c9-b41b-d8b7af21e26a) |

## What was observed on a clean machine

Attempt 2:

- 2 min: `Container had Node.js v18 but project requires >=24`
- `drawmesh_bench.spec.js timeout: SwiftShader software rasterization too slow (test timed out at 45s, needed ~198s)`
- `renderable-transform.spec.js hook timeout: beforeAll creating WebGL context took >90s on SwiftShader`
- `font.spec.js wordWrap test: expected measureText width <=100, got 110 (DejaVu Sans metrics different from Arial)`
- `text-gradient.spec.js: gradient top-color comparison fails due to font-rendering differences in headless Chromium`
- `trigger_level_change.spec.js: async race condition causes 3 loads instead of expected 1 in constrained env`
- 1 min: `Playwright browsers not installed`

Attempt 3:

- 2 min: `Node.js v18.19.1 is below the required >=24.0.0; pnpm not installed`
- `ESLint 10.8.1 requires Node >=22; lint step crashed build`
- `Playwright requires Node >=20; could not install Chromium`
- `renderable-transform.spec.js: beforeAll hook timed out (90s) creating WebGL context in headless software rasterizer`
- `drawmesh_bench.spec.js: benchmark test timed out (45s) under software GL contention`
- `font.spec.js: wordWrap measured 110px, expected <=100px , font metrics differ in headless Chromium`
- `text-gradient.spec.js: gradient top-color comparison fails , headless Chromium renders gradient differently`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
