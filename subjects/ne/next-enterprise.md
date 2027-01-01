# next-enterprise

**Verdict: runs.** Argusic Score 97.8 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Blazity/next-enterprise, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/next-enterprise

## Pinned environment

- Project commit: `877af0f3b427ed402b8019578088e19e744ca8dd`
- Test commit: `877af0f3b427ed402b8019578088e19e744ca8dd`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 2 to 3.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.13 | 2 | 0 | 0 | standard | reviewed on 2026-12-24 | [run](https://argusic.com/run/0e120f61-9334-4782-929c-af09d8fb3ec8) |
| 2 | pass | 93.33 | 4 | 3.7 | 3 | 2 | standard | reviewed on 2026-12-24 | [run](https://argusic.com/run/55131827-f6e7-4680-bb23-66286b72eb56) |
| 3 | pass | 100 | 3 | 3.6 | 2 | 2 | standard | reviewed on 2026-12-24 | [run](https://argusic.com/run/d07defec-1ab8-4d2c-9743-8b1947151a6f) |

## What was observed on a clean machine

Attempt 2:

- 1 min: `System Node.js is v18.19.1 but project requires >=20.9.0`
- 1 min: `pnpm not available on system PATH`
- `Playwright WebKit e2e tests fail: missing system libraries (libgstreamer, libxslt, libevent, etc.)`

Attempt 3:

- 2 min: `System Node.js v18.19.1 below project requirement (>=20.9.0)`
- 1 min: `pnpm not installed on system`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
