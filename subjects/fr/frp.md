# frp

**Verdict: runs.** Argusic Score 97.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/fatedier/frp, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/frp

## Pinned environment

- Project commit: `d20a232996007dfe6ab425abc0a39a3ae9a0889b`
- Test commit: `d20a232996007dfe6ab425abc0a39a3ae9a0889b`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 3; wall time 2.8 to 6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 5 | 6 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/d1c3f059-6741-4ff2-a21d-d077370155fb) |
| 2 | pass with mocks | 92 | 2 | 2.8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/fdb5f921-20c0-4fd6-b7f5-aaab72cbe935) |
| 3 | pass | 100 | 3.5 | 3.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/c57159a2-a02b-4327-a850-5304601481f9) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Go 1.25.0 required but not installed in environment`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
