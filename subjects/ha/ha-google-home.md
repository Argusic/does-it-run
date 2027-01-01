# ha-google-home

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/leikoilja/ha-google-home, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/ha-google-home

## Pinned environment

- Project commit: `de3e73218725913335a9650a270296cfb73e5b77`
- Test commit: `de3e73218725913335a9650a270296cfb73e5b77`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 6.3 to 8.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 0.1 | 6.3 | 0 | 0 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/7d87becd-bebc-484e-9339-fe08edb8bbbf) |
| 2 | pass with mocks | 92 | 1.5 | 8.3 | 0 | 0 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/8cbb402e-f102-41eb-b949-5a6f3be2e9a4) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
