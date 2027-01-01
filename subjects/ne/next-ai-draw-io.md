# next-ai-draw-io

**Verdict: runs.** Argusic Score 97.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/DayuanJiang/next-ai-draw-io, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/next-ai-draw-io

## Pinned environment

- Project commit: `c4ea6957b03095e7fd1940f145c4be53529ab21f`
- Test commit: `c4ea6957b03095e7fd1940f145c4be53529ab21f`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 3; wall time 4.5 to 34.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 32 | 34.1 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/5fd7f518-b2f7-4f01-8fad-eefbbbc0807d) |
| 2 | pass | 100 | 3 | 10.5 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/980ffb7f-17db-4931-b561-4cc8fcb7beb8) |
| 3 | pass | 100 | 2.5 | 4.5 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/ffd2c5e4-8986-4e3b-b51d-85faf9eb3914) |

## What was observed on a clean machine

Attempt 1:

- 4 min: `npm install failed: electron@41 postinstall require() of ES module @electron/get not supported on system Node 18.19.1`
- 2 min: `npm install-scripts gate left esbuild/electron/workerd postinstall binaries unbuilt`

Attempt 2:

- 3 min: `npm install failed due to Node.js 18 incompatibility (electron install requires >=20)`
- `next dev (Turbopack) crashes with 'Too many open files' (os error 24) in container`

Attempt 3:

- 2.5 min: `Node.js v18.19.1 is too old , the project requires Node >=20 (packages like vitest@4, next@16, wrangler@4 all fail on v18). npm install also crashed on the electron postinstall script because @electron/get requires ESM and Node 18 cannot re`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
