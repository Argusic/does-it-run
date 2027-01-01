# relevanceai

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/RelevanceAI/relevanceai, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/relevanceai

## Pinned environment

- Project commit: `af61c229bd171bf8ee78f856a4ebe9309435f034`
- Test commit: `af61c229bd171bf8ee78f856a4ebe9309435f034`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 0.7 to 1.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.5 | 1.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/732bc1d8-dffb-4764-8f8a-d84197b62805) |
| 2 | pass with mocks | 92 | 0.2 | 0.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/c52b14d2-30b7-4ca2-855a-88fe28a9d416) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
