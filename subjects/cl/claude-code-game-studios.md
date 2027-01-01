# Claude-Code-Game-Studios

**Verdict: runs with mocks.** Argusic Score 68 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Donchitos/Claude-Code-Game-Studios, licensed MIT, written in Shell.

Evidence and recordings: https://argusic.com/subject/claude-code-game-studios

## Pinned environment

- Project commit: `7ed2c3e9c46c880c9780fbce49266e7edfa15141`
- Test commit: `7ed2c3e9c46c880c9780fbce49266e7edfa15141`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, no run possible
- Valid runs: 3; wall time 2.9 to 7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 6.5 | 7 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/16dc82ca-9d2b-48f2-a7d3-435fcd875227) |
| 2 | pass with mocks | 92 | 4 | 4.4 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/8bf13cfb-9019-4fce-b1d0-e7efeac45699) |
| 3 | fail | 20 | n/a | 2.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/b527101d-997a-4c35-9d18-756f26cd5680) |

## What was observed on a clean machine

Attempt 1:

- 0.5 min: `PyYAML not installed for Python 3`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
