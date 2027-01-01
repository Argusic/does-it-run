# tiki

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/boolean-maybe/tiki, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/tiki

## Pinned environment

- Project commit: `872cc5ff178a698f976b0d50570c4d0738dfd92d`
- Test commit: `872cc5ff178a698f976b0d50570c4d0738dfd92d`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 6 to 8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 4 | 8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/52bb0437-3be2-4afe-aaa9-8d16cd325f8d) |
| 2 | pass | 100 | 4.5 | 6 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/f727c4a3-0435-47a2-ab29-6f052828f563) |

## What was observed on a clean machine

Attempt 2:

- 1.5 min: `Go not installed in container , required to build the project`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
