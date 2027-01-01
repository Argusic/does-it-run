# codejar

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/antonmedv/codejar, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/codejar

## Pinned environment

- Project commit: `32f7a803cccb191ff10f550dc58403c6b2eb311e`
- Test commit: `32f7a803cccb191ff10f550dc58403c6b2eb311e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 2.6 to 5.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 1.5 | 5.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/7721a0d5-88b9-4903-891a-8dfeb23d5aea) |
| 2 | pass with mocks | 92 | 0.5 | 2.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/3dd3d9c3-b4c3-47f2-9e81-3e0b7081fc55) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
