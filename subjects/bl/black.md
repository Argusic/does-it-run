# black

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/psf/black, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/black

## Pinned environment

- Project commit: `8c3bb760e63615a148e3bcfbba1a1450517670ca`
- Test commit: `8c3bb760e63615a148e3bcfbba1a1450517670ca`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 6 to 6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.5 | 6 | 1 | 1 | standard | reviewed on 2027-01-02 | [run](https://argusic.com/run/bd7dfc48-ccab-4a5e-91ed-5777225cc5c2) |

## What was observed on a clean machine

Attempt 1:

- `6 color-related tests in test_black.py fail because Click's CliRunner doesn't emit ANSI escape codes (e.g., \033[1m) in test invocations without a real TTY`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
