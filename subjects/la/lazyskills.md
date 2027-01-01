# lazyskills

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/alvinunreal/lazyskills, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/lazyskills

## Pinned environment

- Project commit: `4ce98ca91650d3a0154cd93bbed50fd65771f7b4`
- Test commit: `4ce98ca91650d3a0154cd93bbed50fd65771f7b4`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 3.5 to 7.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 5 | 3.5 | 0 | 0 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/f598ee04-08b8-4d5c-9947-9922179d0b30) |
| 2 | pass | 100 | 2 | 7.8 | 1 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/d6e874f1-6f9a-492a-bf16-b2adb8021a1b) |

## What was observed on a clean machine

Attempt 2:

- 2 min: `Go binary not found in container (needed go 1.26.3+ per go.mod, apt only has 1.22)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
