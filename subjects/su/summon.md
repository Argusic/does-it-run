# summon

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/cyberark/summon, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/summon

## Pinned environment

- Project commit: `d42f0517dd7ef31e6cbbadb6e1963394d6aab90b`
- Test commit: `d42f0517dd7ef31e6cbbadb6e1963394d6aab90b`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 2 to 4.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 3 | 4.8 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/964beb47-23cf-4d54-b5e2-1e76b284a23b) |
| 2 | pass with mocks | 92 | 3 | 2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/8f17dab0-06cd-4ce9-91c9-e09388556dac) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `go: not found in container (no Go toolchain, no Docker for the scripted test path)`
- 1 min: `mock Conjur server exited after its launching shell ended (connection refused)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
