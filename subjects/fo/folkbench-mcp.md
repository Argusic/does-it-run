# folkbench-mcp

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/realMatthewhsu/folkbench-mcp, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/folkbench-mcp

## Pinned environment

- Project commit: `66c00fd68f5cf240ef5821d0a6c2294d43c53625`
- Test commit: `66c00fd68f5cf240ef5821d0a6c2294d43c53625`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 1.5 to 1.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 1.5 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/f4cca471-914c-4c50-8920-d76dca44fa02) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Node.js v18.19.1 does not satisfy project requirement >=22.18.0`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
