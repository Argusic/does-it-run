# dots

**Verdict: runs.** Argusic Score 97.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/feder-cr/dots, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/dots

## Pinned environment

- Project commit: `2ff9848c1c8a80460d89242d97beacf23dff05ca`
- Test commit: `2ff9848c1c8a80460d89242d97beacf23dff05ca`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 3; wall time 0.9 to 9.3 minutes
- Methodology: version 1.7, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 0.7 | 9.3 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/47c8b8d8-a024-4742-a41b-8bb5faedfbb1) |
| 2 | pass | 100 | 1 | 6.5 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/17752adc-d9c1-40dc-bcc3-9aacbe3d5c96) |
| 3 | pass | 100 | 0.14 | 0.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/e4fa15cb-aba6-4fe6-815a-8f37d987e8aa) |

## What was observed on a clean machine

No error was recorded during the valid runs.

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
