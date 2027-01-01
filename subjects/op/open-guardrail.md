# open-guardrail

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/alibaba/open-guardrail, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/open-guardrail

## Pinned environment

- Project commit: `27aed856ccf71cf93f504e1b25c2246ccc21f5e3`
- Test commit: `27aed856ccf71cf93f504e1b25c2246ccc21f5e3`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 4.9 to 7.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 6 | 4.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/b2888bae-54bc-472b-a580-cc5a4779f350) |
| 2 | pass | 100 | 2 | 7.7 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/5ed57fcc-c30d-4648-95ab-6c61a6e82653) |

## What was observed on a clean machine

Attempt 2:

- 2 min: `Go 1.27.5 not installed in container`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
