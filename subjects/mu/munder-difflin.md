# munder-difflin

**Verdict: runs.** Argusic Score 97.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/HarnessMD/munder-difflin, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/munder-difflin

## Pinned environment

- Project commit: `6dcda2d2dada0ba0fc461486b65ac8ca5b57d3b4`
- Test commit: `6dcda2d2dada0ba0fc461486b65ac8ca5b57d3b4`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 3; wall time 7.1 to 15.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 4 | 15.4 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/fbb1d783-4dcd-45c0-962d-cf9c2cf671ce) |
| 2 | pass with mocks | 92 | 9 | 9.9 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/72b90dab-c123-46b0-96f2-108d021220b4) |
| 3 | pass | 100 | 1 | 7.1 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/3367b8ec-d386-4364-9e72-45977a133dcd) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
