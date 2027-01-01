# claude-code-memory-setup

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/lucasrosati/claude-code-memory-setup, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/claude-code-memory-setup

## Pinned environment

- Project commit: `a89c275e139d25deb01529e6c7f1954844164ff7`
- Test commit: `a89c275e139d25deb01529e6c7f1954844164ff7`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 2.5 to 5.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 5.4 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/3f086067-7f80-437a-9ab5-0959eba9ea69) |
| 2 | pass with mocks | 92 | 1 | 2.5 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/ae108224-7ffd-4d06-9012-177e59a968e9) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
