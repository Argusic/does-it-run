# web-app

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/valhalla/web-app, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/web-app

## Pinned environment

- Project commit: `f7a1dc504347589a1c8e3e4dcfb95b15e555113c`
- Test commit: `f7a1dc504347589a1c8e3e4dcfb95b15e555113c`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 9.4 to 10.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 0.18 | 10.3 | 1 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/0eeec667-8139-474c-bb5b-8aecdd468274) |
| 2 | pass | 100 | 25 | 9.4 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/3828c3ac-6ca0-4fdb-98e3-526b32376de7) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `Node 18 too old for vite 7 / vitest 4: crypto.hash missing`

Attempt 2:

- 15 min: `crypto.hash is not a function , Node 18 lacks this API added in Node 21, but Vite 7.3 requires Node>=22`
- 5 min: `jsdom 27 uses @exodus/bytes (ESM-only) via html-encoding-sniffer which does require() on Node 18, breaking the vmForks pool`
- 5 min: `@tailwindcss/vite 4.0.0 crashed processing maplibre-gl.css with 'Cannot convert undefined or null to object'`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
