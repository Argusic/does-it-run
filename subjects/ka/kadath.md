# KADATH

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/i3T4AN/KADATH, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/kadath

## Pinned environment

- Project commit: `db7a6438d98c18d590b78b2146dc3bcd2c4ea0ef`
- Test commit: `db7a6438d98c18d590b78b2146dc3bcd2c4ea0ef`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 4.2 to 4.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.4 | 4.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/3b65f5cf-5224-4d99-a89e-56d1a31b3c0a) |
| 2 | pass with mocks | 92 | 2 | 4.3 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/c73bb38b-0b9c-48c1-94c7-e6bea8f8f482) |

## What was observed on a clean machine

Attempt 2:

- 1 min: `pip install failed due to externally-managed-environment`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
