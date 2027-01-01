# product-shots

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/motiful/product-shots, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/product-shots

## Pinned environment

- Project commit: `063c508b0b7f4db5cda89f10bdf20df25026dfc5`
- Test commit: `063c508b0b7f4db5cda89f10bdf20df25026dfc5`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 1.6 to 2.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 0.1 | 1.6 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/2faf7ebf-4726-4bdc-9bda-b94eab7460d4) |
| 2 | pass with mocks | 92 | 0.08 | 2.9 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/afee6209-763e-4bf9-87fb-48e3230807b4) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `pip install failed with externally-managed-environment (PEP 668)`

Attempt 2:

- 2 min: `setup.sh fails on Debian/Ubuntu 24.04+ due to PEP 668 externally-managed Python environment , pip install requests/Pillow fails with 'externally-managed-environment'`
- `docs/how-it-works.md referenced in README does not exist`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
