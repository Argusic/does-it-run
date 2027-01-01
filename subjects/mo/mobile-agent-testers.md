# mobile-agent-testers

**Verdict: runs.** Argusic Score 73.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/pierridotite/mobile-agent-testers, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/mobile-agent-testers

## Pinned environment

- Project commit: `9c921cbf3fcb0012d61cb6aa94cc4f94e1714cac`
- Test commit: `9c921cbf3fcb0012d61cb6aa94cc4f94e1714cac`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 3; wall time 1.9 to 2.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.1 | 2.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/885db4c6-24a3-4ed3-8fe9-cba12124d203) |
| 2 | fail | 20 | n/a | 2.8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/fe50d588-242b-438b-a037-6e38f688e964) |
| 3 | pass | 100 | 0 | 1.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/d47e1781-0ab5-4a01-9373-2ee11275c227) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
