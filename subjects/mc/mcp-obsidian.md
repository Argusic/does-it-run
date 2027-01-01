# mcp-obsidian

**Verdict: runs.** Argusic Score 94.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/MarkusPfundstein/mcp-obsidian, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/mcp-obsidian

## Pinned environment

- Project commit: `5ee0b84fa8319fd2fdf0db0ee1febb065e712a15`
- Test commit: `5ee0b84fa8319fd2fdf0db0ee1febb065e712a15`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 3; wall time 1.1 to 4.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 0.1 | 3.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/f67cd02c-e372-47ac-8a57-8a1c95b2acba) |
| 2 | pass with mocks | 92 | 2 | 4.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/5097d80b-d63f-454c-b7cf-7d00fcb8f185) |
| 3 | pass | 100 | 0.5 | 1.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/e459b5f8-46a0-4014-bf09-15a51e946ff3) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
