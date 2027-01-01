# martin-loop

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Keesan12/martin-loop, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/martin-loop

## Pinned environment

- Project commit: `73ba27b104ae53de8e15ad5e0cfe673194cf0146`
- Test commit: `73ba27b104ae53de8e15ad5e0cfe673194cf0146`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 16.6 to 27.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 16 | 16.6 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/5a8f76d6-6f4b-4b8b-b29e-d14fa9ff8522) |
| 2 | pass | 100 | 25 | 27.9 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/01133d07-49e2-44de-9add-cc4eb721d938) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `Node 18 installed, need >=20`
- 1 min: `pnpm not available`
- 1 min: `esbuild build script blocked by pnpm config`
- 1 min: `Stale .npmrc file in repo root caused 2 script-test failures`
- `12 vitest failures in @martin/cli: version-notice and error-text assertions mismatch`

Attempt 2:

- 1 min: `pnpm not installed`
- `Node.js v18.19.1 below required v20 (MCP package engine check warns but build/tests work)`
- 2 min: `Live npm version check injected version notice into stderr, breaking 10 CLI tests`
- `12 script-level tests fail (3 failures, 9 propagated) due to missing pnpm on child-process PATH and Node 18 not supporting import.meta.dirname`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
