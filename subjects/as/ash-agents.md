# ash-agents

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/EthanXiang777/ash-agents, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/ash-agents

## Pinned environment

- Project commit: `e681c71bb8f73027e0177b8c18acfd445baa03a2`
- Test commit: `e681c71bb8f73027e0177b8c18acfd445baa03a2`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 6.4 to 7.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 1.5 | 6.4 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/8504bd32-0881-462a-a37f-2cf24a28e5e5) |
| 2 | pass with mocks | 92 | 12 | 7.4 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/36e29025-6bb8-49fe-9784-e5b7c7cb50ac) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
