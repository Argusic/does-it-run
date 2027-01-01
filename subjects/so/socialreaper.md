# socialreaper

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/ScriptSmith/socialreaper, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/socialreaper

## Pinned environment

- Project commit: `c41d48f1043234bec3838f790dacee248a4cb327`
- Test commit: `c41d48f1043234bec3838f790dacee248a4cb327`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 1.6 to 2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 1 | 1.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/733617e9-8bab-4037-bea5-54b4b8955ba9) |
| 2 | pass with mocks | 92 | 0.5 | 2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/44981526-f8e1-4423-8a01-692c31beeb1b) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
