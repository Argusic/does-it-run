# clipy-cli

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/clipy-recorder/clipy-cli, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/clipy-cli

## Pinned environment

- Project commit: `e092c171bbcdb235649d12ea6e3989b01d2bf47c`
- Test commit: `e092c171bbcdb235649d12ea6e3989b01d2bf47c`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 6.9 to 13.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 20 | 13.3 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/c4aa3522-c288-4f85-a62f-2fb64411eab4) |
| 2 | pass with mocks | 92 | 6 | 6.9 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/80b51f3d-e697-4866-b103-89e6c4497905) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `lsof is not installed on the system, causing Chrome for Clipy ownership probes to fail in processProbe.ts`

Attempt 2:

- 1 min: `lsof not installed - 7 test failures in chrome-for-clipy/extension-abort`
- `playwright not installed - 3 test files skipped gracefully`
- `3 test files hang indefinitely on child process spawn with Node 18`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
