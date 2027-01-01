# repobrain

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/study8677/repobrain, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/repobrain

## Pinned environment

- Project commit: `80ff765f6833627f1d57d3231dc6e8a8e17bf177`
- Test commit: `80ff765f6833627f1d57d3231dc6e8a8e17bf177`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 3.9 to 6.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 1.1 | 6.1 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/e5cd3f98-7a59-4854-88d1-5826a030d9e8) |
| 2 | pass | 100 | 3.2 | 3.9 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/a257696c-e254-469e-8c85-91da5a0ce9b6) |

## What was observed on a clean machine

Attempt 1:

- 0.5 min: `pipx was not installed, and 'python3 -m pip install --user pipx' was rejected by PEP 668 externally-managed-environment.`
- 1 min: `'rb', 'rb-ask', 'rb-refresh', 'rb-context', and 'rb-mcp' were not found in the default non-login shell because ~/.local/bin was not on PATH.`
- 0.2 min: `'rb --version' exited 2 with 'No such option: --version'.`

Attempt 2:

- `No API key or logged-in headless CLI available; full rb-refresh and rb-ask require a configured provider`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
