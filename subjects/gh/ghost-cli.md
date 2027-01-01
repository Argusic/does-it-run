# Ghost-CLI

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/TryGhost/Ghost-CLI, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/ghost-cli

## Pinned environment

- Project commit: `f94757c497311b568c55d2a6eedce3fc03b8cbb2`
- Test commit: `f94757c497311b568c55d2a6eedce3fc03b8cbb2`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 1.5 to 2.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 2.4 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/d343020b-08a7-446a-b7e4-988d7b634366) |
| 2 | pass with mocks | 92 | 7 | 1.5 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/1af06bcc-45aa-4649-88c5-52b1daac5cfc) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
