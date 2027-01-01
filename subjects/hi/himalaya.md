# himalaya

**Verdict: runs.** Argusic Score 93.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/pimalaya/himalaya, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/himalaya

## Pinned environment

- Project commit: `88f1c38281c3aa563b44a090bfa839e9d718145c`
- Test commit: `88f1c38281c3aa563b44a090bfa839e9d718145c`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 3; wall time 2.6 to 9.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0 | 2.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/8fe7efd5-038a-4328-98c1-0ec41748d620) |
| 2 | pass | 100 | 3 | 3.8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/1e06b9c6-60de-4ae1-ba9a-416fca4850bd) |
| 3 | fail | 80 | 3 | 9.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/1d7aed69-fc65-47bb-b8b6-03f45237a1aa) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
