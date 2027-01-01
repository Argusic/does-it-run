# skill-validator

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/agent-ecosystem/skill-validator, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/skill-validator

## Pinned environment

- Project commit: `08e2f74a9b34702e1f3bef87b625eaed180ec25a`
- Test commit: `08e2f74a9b34702e1f3bef87b625eaed180ec25a`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 1.8 to 5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.2 | 1.8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/4c7d3d4a-aa38-444b-b818-3b5439260abd) |
| 2 | pass with mocks | 92 | 2.5 | 5 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/bb3b096f-cacb-42cc-837f-aa0200bacc72) |

## What was observed on a clean machine

Attempt 2:

- 0.5 min: `Go compiler not installed in container`
- 0.5 min: `Initial download URL linux-x64 returned 404`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
