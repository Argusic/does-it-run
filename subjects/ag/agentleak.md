# agentleak

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/yagobski/agentleak, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/agentleak

## Pinned environment

- Project commit: `1d213615fb48008ac7a2e0c352bccfb28f46d32e`
- Test commit: `1d213615fb48008ac7a2e0c352bccfb28f46d32e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 4.8 to 23.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 9 | 4.8 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/b09cb087-047a-4eae-9261-875f8d0c72d5) |
| 2 | pass | 100 | 0.35 | 23.8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/74d860a4-72ab-4447-b72a-c1d48e1c3658) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `PEP 668 prevented system pip install; worked around with a local venv`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
