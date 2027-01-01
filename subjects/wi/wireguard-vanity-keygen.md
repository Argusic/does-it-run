# wireguard-vanity-keygen

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/axllent/wireguard-vanity-keygen, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/wireguard-vanity-keygen

## Pinned environment

- Project commit: `8bc503b5b6dc0cdc912bf457b4d662e1d153cdcc`
- Test commit: `8bc503b5b6dc0cdc912bf457b4d662e1d153cdcc`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 2.2 to 5.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2.5 | 5.8 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/6d738443-fe97-4ad3-a7b1-1bc9597f7f1a) |
| 2 | pass | 100 | 0.5 | 2.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/ad7c2e33-a9f9-4e75-ba3a-6e72a794772b) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Go compiler not found in container`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
