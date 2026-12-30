# framework

**Verdict: runs.** Argusic Score 93.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/observablehq/framework, licensed ISC, written in TypeScript.

Evidence and recordings: https://argusic.com/run/211faec5-10cc-45dd-a036-05b73f69496d

## Pinned environment

- Project commit: `85e843e6acfa3dbe93129c125156352c9c50b697`
- Test commit: `85e843e6acfa3dbe93129c125156352c9c50b697`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 10.9 to 17.8 minutes
- Methodology: version 1.8, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 80 | 0.5 | 15.6 | 2 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/211faec5-10cc-45dd-a036-05b73f69496d) |
| 2 | pass | 100 | 1 | 17.8 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/ed925cc9-be22-4419-be55-bc6546cadf71) |
| 3 | pass | 100 | 11 | 10.9 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/619f6556-ee39-40c3-933a-92dd53b4cb68) |

## What was observed on a clean machine

Attempt 1:

- `Test failure: archives.posix - zip binary not found in container`
- `Test failure: within() asserts CWD named framework, but dir is repo`

Attempt 2:

- 0.5 min: `Test test/path-test.ts hardcoded '../framework/dist' expecting CWD at /work/framework but container has /work/repo`
- 1 min: `'zip' command not found , archive loader test for archives.posix fails with exit code 127`

Attempt 3:

- 5 min: `zip command not found (no root to install): test/input/build/archives.posix fails for dynamic zip data loader with edge-case file content containing EOCD signature`
- 1 min: `within(path) test expects CWD to be inside a directory named 'framework' (test assumption about directory name)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
