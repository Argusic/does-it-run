# microsoft/terminal

**Verdict: not yet verified.** Argusic Score 20 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/microsoft/terminal, licensed MIT, written in C++.

Evidence and recordings: https://argusic.com/subject/microsoft-terminal

## Pinned environment

- Project commit: `1d425d295a6ea8913dad6ac5af5e7da5d65259e8`
- Test commit: `1d425d295a6ea8913dad6ac5af5e7da5d65259e8`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible
- Valid runs: 1; wall time 0.6 to 0.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | 5 | 0.6 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/4a8ded3c-edcf-4c5e-89b5-0216a404bb3c) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `Platform mismatch: Windows-only C++/WinUI application (microsoft/terminal) running on Linux (Ubuntu 24.04). Requires VS 2026, Windows SDK 10.0.26100, MSBuild, .NET Framework 4.7.2, and Windows 10+ to build and run.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
