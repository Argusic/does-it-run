# abell

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/abelljs/abell, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/abell

## Pinned environment

- Project commit: `7f58349a08ba4223fa6e80006435fca7b8036d17`
- Test commit: `7f58349a08ba4223fa6e80006435fca7b8036d17`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 4.4 to 5.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 4 | 4.4 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/082d3e53-630b-4559-8e2e-c3bd942ccd99) |
| 2 | pass | 100 | 6 | 5.2 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/6696afc0-7dcb-438f-9279-638e4d916711) |

## What was observed on a clean machine

Attempt 2:

- 2 min: `pnpm not installed , tried npm install -g pnpm but global prefix was owned by root`
- 1 min: `pnpm install rejected because esbuild@0.14.54, esbuild@0.18.20, nodemon@2.0.16 build scripts were not approved`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
