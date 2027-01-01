# nanolize

**Verdict: runs.** Argusic Score 90 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/NVlabs/nanolize, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/nanolize

## Pinned environment

- Project commit: `09e3648feb51d93447f33d1d2f8e1bf89e7324bb`
- Test commit: `09e3648feb51d93447f33d1d2f8e1bf89e7324bb`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 3; wall time 37.7 to 87 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | timeout | none | n/a | 87 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/ee4ffb78-b158-4f7b-9e18-562a4350127f) |
| 2 | pass | 100 | 11.1 | 48.5 | 3 | 3 | standard | reviewed on 2026-12-28 | [run](https://argusic.com/run/7fe90916-bd20-4d10-a0f7-0a851d4637b8) |
| 3 | pass | 80 | 0.3 | 37.7 | 2 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/984b3480-cac4-4b06-b57c-04afa4186805) |

## What was observed on a clean machine

Attempt 2:

- `Sandbox execution fails: no bwrap/user-namespace for mount operations in container`
- `test_es_slowdown: 6 failures - time-multiplexing tests flaky in constrained/slow container`
- `test_recovered_tests: subprocess execution tests fail in container`

Attempt 3:

- 4 min: `test_dependencies.LendingTests fails , no sandbox (bwrap) available; user/mount namespaces not permitted in container`
- 4 min: `test_design_waves_node timeout , requires Node.js test fixture setup not present`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
