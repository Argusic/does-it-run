# pyTermTk

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/ceccopierangiolieugenio/pyTermTk, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/pytermtk

## Pinned environment

- Project commit: `94113a455b3abad32231a9a2bd2f52198d6cf177`
- Test commit: `94113a455b3abad32231a9a2bd2f52198d6cf177`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 1.6 to 2.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 12 | 1.6 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/edc6f772-b4e8-4951-9ef9-5f87506855f9) |
| 2 | pass | 100 | 2 | 2.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/f3e265b5-0ca7-4c40-8601-1e6175d372cb) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `pip install requires --break-system-packages or a venv due to PEP 668`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
