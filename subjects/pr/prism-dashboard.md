# Prism-Dashboard

**Verdict: runs with mocks.** Argusic Score 71 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/BangerTech/Prism-Dashboard, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/prism-dashboard

## Pinned environment

- Project commit: `fa875917cebfee584045e54133b3c743e8a30272`
- Test commit: `fa875917cebfee584045e54133b3c743e8a30272`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 3.9 to 6.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 50 | 4 | 3.9 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/8df666e5-5ff5-4f62-a207-21516f44f946) |
| 2 | pass with mocks | 92 | 2 | 6.1 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/f7447620-cb74-47ac-914b-c4778d825307) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `jsdom latest version requires Node ^22 or >=24, but container has Node 18`

Attempt 2:

- 2 min: `pip install homeassistant failed: externally-managed-environment`
- `scripts/build.js not in repo (gitignored per .gitignore)`
- `HA optionally fails to build netifaces (aiodiscover dep) and pyspeex-noise`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
