# new-term-radar

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/zhuyansen/new-term-radar, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/new-term-radar

## Pinned environment

- Project commit: `fe67ff1acab728141644a4a9741295469b4feee6`
- Test commit: `fe67ff1acab728141644a4a9741295469b4feee6`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 0.8 to 4.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 2 | 4.8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/ed1ea376-1369-4bcb-bea9-297630824f9e) |
| 2 | pass | 100 | 0.1 | 0.8 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/a53d8409-b4a7-4ef6-ad3c-a7a5f074c1ee) |

## What was observed on a clean machine

Attempt 2:

- 0.6 min: `test_mail_html_renders_tables failed: ModuleNotFoundError for markdown (optional dependency)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
