# wg-cmd

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/AndrianBdn/wg-cmd, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/wg-cmd

## Pinned environment

- Project commit: `74021e399d21f4f30c73d6bc5f1f833b9ed8faea`
- Test commit: `74021e399d21f4f30c73d6bc5f1f833b9ed8faea`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 3.5 to 3.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 3 | 3.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/87fb6a03-7e9b-4998-816f-373fe902bd64) |
| 2 | pass with mocks | 92 | 2 | 3.5 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/ae846621-fd35-47e9-9970-c379633ec85c) |

## What was observed on a clean machine

Attempt 2:

- 1 min: `go command not found`
- 1 min: `/etc/wireguard directory does not exist`
- 2 min: `could not open a new TTY: open /dev/tty: no such device or address`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
