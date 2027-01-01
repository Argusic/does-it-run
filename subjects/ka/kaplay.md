# kaplay

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/kaplayjs/kaplay, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/kaplay

## Pinned environment

- Project commit: `6b6d01d63b790ecc22e1cbfd03577a4d9ad4ddda`
- Test commit: `6b6d01d63b790ecc22e1cbfd03577a4d9ad4ddda`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 3.1 to 6.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 5 | 6.8 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/c4794346-deb2-4b0a-94fe-4621ebd6c453) |
| 2 | pass | 100 | 3.78 | 3.1 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/aa4287e6-c9d0-4947-ace0-b30c1d5e2f09) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Node.js v18 too old (requires >=24)`

Attempt 2:

- 1.5 min: `Node.js v18.19.1 is incompatible (package.json requires >=24); build script uses .ts extensions unsupported by v18`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
