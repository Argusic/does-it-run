# nestjs-otel

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/pragmaticivan/nestjs-otel, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/nestjs-otel

## Pinned environment

- Project commit: `286dc2e975cf27b3682a6ac2686096165b53374c`
- Test commit: `286dc2e975cf27b3682a6ac2686096165b53374c`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 1.6 to 4.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 18 | 4.5 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/d56e2eb5-c9e3-4574-b4b6-b512d13b250e) |
| 2 | pass | 100 | 0.2 | 1.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/779bd1a0-24dc-4b69-823a-774974fe84a1) |

## What was observed on a clean machine

Attempt 1:

- 4 min: `System Node.js is v18.19.1 but project engines require >= 22`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
