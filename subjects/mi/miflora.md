# miflora

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/basnijholt/miflora, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/miflora

## Pinned environment

- Project commit: `e092814334b062a75a09c5173cfed8e24a940607`
- Test commit: `e092814334b062a75a09c5173cfed8e24a940607`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 1.3 to 1.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 3 | 1.3 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/31b16645-4335-4998-ad50-297abdd775fa) |
| 2 | pass with mocks | 92 | 1.2 | 1.4 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/bca2a16c-ef9e-4284-a583-e454a472375f) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `externally-managed-environment blocked system-wide pip install`
- 1 min: `git-based version detection produced invalid version 'unknown+ge092814' (no git tags)`

Attempt 2:

- 0.3 min: `System Python environment is externally managed (PEP 668)`
- 0.2 min: `No git tag existed so version resolved to 'unknown+ge092814', rejected by modern setuptools`
- 0.1 min: `miflora/_version.py imports setuptools at import time causing ModuleNotFoundError`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
