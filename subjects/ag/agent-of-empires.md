# agent-of-empires

**Verdict: runs.** Argusic Score 46.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/agent-of-empires/agent-of-empires, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/agent-of-empires

## Pinned environment

- Project commit: `fe03fdfbc78a8641c723b9e9b5c88e607710c175`
- Test commit: `fe03fdfbc78a8641c723b9e9b5c88e607710c175`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 3; wall time 1.7 to 42.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 12.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/ca490b30-0bc6-457a-acfb-5ef514f493be) |
| 2 | fail | 20 | n/a | 1.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/b5c86e2f-be8d-478b-a735-406f3a4d0906) |
| 3 | pass | 100 | 28 | 42.8 | 4 | 4 | standard | reviewed on 2026-12-25 | [run](https://argusic.com/run/8a7094ee-2617-492d-935d-bf4f68bae5fa) |

## What was observed on a clean machine

Attempt 3:

- 2 min: `Rust toolchain not installed`
- 1 min: `tmux not found (required prerequisite)`
- 2 min: `Node.js v18 too old (project requires >=22)`
- 1 min: `6 unit test failures from Node v18 and umask 0002`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
