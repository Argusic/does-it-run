# gh-dash

**Verdict: runs.** Argusic Score 90.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/dlvhdr/gh-dash, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/gh-dash

## Pinned environment

- Project commit: `1b14dd961ea47e2ad53eae5fed7fc942219bcc01`
- Test commit: `1b14dd961ea47e2ad53eae5fed7fc942219bcc01`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, no run possible, real run
- Valid runs: 3; wall time 1.9 to 16 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 5 | 16 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/d690a611-5bdd-4194-9acc-6cef95acd58d) |
| 2 | fail | 80 | 2 | 2.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/db16c0bb-e37e-41d0-b3dd-196fb374ca27) |
| 3 | pass | 100 | 25 | 1.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/0a49e8e3-e7c4-449b-8e11-6407feed8cb5) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
