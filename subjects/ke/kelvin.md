# kelvin

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/stefanwichmann/kelvin, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/kelvin

## Pinned environment

- Project commit: `f95e496ba18f67db4ce7bd9f9739b1585597a1de`
- Test commit: `f95e496ba18f67db4ce7bd9f9739b1585597a1de`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 2.9 to 3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2.5 | 3 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/9707426b-12ec-4021-aa43-707d3ce56366) |
| 2 | pass with mocks | 92 | 8 | 2.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/3ceaaba3-9186-469a-a808-f0b6f65c9806) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
