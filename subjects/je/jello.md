# jello

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/kellyjonbrazil/jello, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/jello

## Pinned environment

- Project commit: `64455e875af1d483b81b4970688a5f4d771833cc`
- Test commit: `64455e875af1d483b81b4970688a5f4d771833cc`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 0.6 to 0.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 1.5 | 0.6 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/4e3bfa81-2537-48b4-a685-ff1142f07340) |
| 2 | pass | 100 | 0.12 | 0.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/5d5298db-109d-45ca-bb17-437d03bd364e) |

## What was observed on a clean machine

Attempt 1:

- 0.5 min: `pip3 install failed: externally-managed-environment (PEP 668)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
