# ruff

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/astral-sh/ruff, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/ruff

## Pinned environment

- Project commit: `798f3656eff8b4f326f8a734bac42712ca91ee63`
- Test commit: `798f3656eff8b4f326f8a734bac42712ca91ee63`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 26.7 to 46.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 31 | 46.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/7c04e6cc-b5ad-49fa-b8a7-d7f2e6eadcc9) |
| 2 | pass | 100 | 5.4 | 41 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/455ec14e-d5a1-45ad-aa2d-95679849cf15) |
| 3 | pass | 100 | 27 | 26.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/d65c61da-cf40-49a8-a6b8-81a6b90461cf) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
