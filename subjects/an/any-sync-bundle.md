# any-sync-bundle

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/grishy/any-sync-bundle, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/any-sync-bundle

## Pinned environment

- Project commit: `4d55fb8316534881cb85ae4c2991f575c23cd83b`
- Test commit: `4d55fb8316534881cb85ae4c2991f575c23cd83b`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 4.4 to 5.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 4.5 | 4.4 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/0926b636-a9f3-499c-bee6-f37e847b0f49) |
| 2 | pass | 100 | 2 | 5.5 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/ecb7e11e-67e5-4859-b353-ebd1e6b2fad5) |

## What was observed on a clean machine

Attempt 1:

- 2.5 min: `Go 1.27.5 not found in system`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
