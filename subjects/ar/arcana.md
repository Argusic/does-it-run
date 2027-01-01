# arcana

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/tyxben/arcana, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/arcana

## Pinned environment

- Project commit: `1774ae3dbf2644f9a026c7823dcb29cccae31595`
- Test commit: `1774ae3dbf2644f9a026c7823dcb29cccae31595`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 1.7 to 2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 0.1 | 2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/2722b0aa-a9f7-4479-8958-e862cdc15ae1) |
| 2 | pass | 100 | 1 | 1.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/441c7635-8974-4007-a709-d8aadd589762) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
