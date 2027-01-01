# veritas-kanban

**Verdict: runs.** Argusic Score 60 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/BradGroux/veritas-kanban, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/veritas-kanban

## Pinned environment

- Project commit: `7270d57ca09d9d44d8d298f096e86c2344d9db23`
- Test commit: `7270d57ca09d9d44d8d298f096e86c2344d9db23`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 2; wall time 25.4 to 27.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 12 | 25.4 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/e8f380e3-102d-4a1e-9773-246dc466205c) |
| 2 | fail | 20 | n/a | 27.5 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/bab77c2f-bf7e-4246-baf6-614095480e71) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `Node.js 18 found but project requires >=24`
- 2 min: `Chromium not found at /opt/google/chrome/chrome for Playwright tests`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
