# tun2socks

**Verdict: runs.** Argusic Score 73.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/xjasonlyu/tun2socks, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/tun2socks

## Pinned environment

- Project commit: `5d9fac67bb1095a5d2bd959216f85e6434524731`
- Test commit: `5d9fac67bb1095a5d2bd959216f85e6434524731`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 3; wall time 0.5 to 2.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 5 | 2.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/6f70f9f4-8814-4fc8-a31b-6249d5c63822) |
| 2 | pass | 100 | 1 | 1.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/cec6cac2-ac58-4adf-a71e-b17b3d717faf) |
| 3 | fail | 20 | n/a | 0.5 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/81479261-c9e7-4328-b1c4-c1d27e09f3d4) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
