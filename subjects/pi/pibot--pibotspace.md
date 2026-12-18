# PiBot

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/pibotspace/PiBot, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/run/f0796f0f-539f-4590-808e-0e283c029406

## Pinned environment

- Project commit: `ab5b2f180f1f99e2b07c5d3caecf91e63d988e66`
- Test commit: `ab5b2f180f1f99e2b07c5d3caecf91e63d988e66`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 23.7 to 47.3 minutes
- Methodology: version 1.6, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 5 | 23.7 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/f0796f0f-539f-4590-808e-0e283c029406) |
| 2 | pass | 100 | 44 | 47.3 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/5b2e2d3a-94b8-4c7a-b38c-4c22d6ba6153) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `unzip not installed in container, causing zip.test.ts to fail`
- 5 min: `pnpm typecheck (tsc -b) killed by SIGKILL due to 8 GB cgroup memory limit with 70+ TypeScript project references`

Attempt 2:

- 5 min: `System unzip not available causes zip.test.ts to fail`
- 15 min: `tsc -b (72 project references) OOM-killed due to container memory limits`
- 2 min: `Electron SUID sandbox fails in container (no root)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
