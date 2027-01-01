# tiny-lsm

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Vanilla-Beauty/tiny-lsm, licensed MIT, written in C++.

Evidence and recordings: https://argusic.com/subject/tiny-lsm

## Pinned environment

- Project commit: `838b53b6e989c1a5efa36e2a136b0e3a775b517a`
- Test commit: `838b53b6e989c1a5efa36e2a136b0e3a775b517a`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 13.9 to 15.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 15.2 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/7f3af560-5e3d-46b3-91b4-81eb50661849) |
| 2 | pass | 100 | 13 | 13.9 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/95de841f-f6b3-4683-b539-9c782524ec11) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `gmock package not available in xmake-repo`
- 2 min: `pybind11 requires Python dev headers not installed`
- 1 min: `unzip binary not available in container`
- 1 min: `xmake local-repo 'build' directory didn't exist`

Attempt 2:

- 5 min: `xmake not installed; repo dependency 'build' missing`
- 1 min: `gmock package not found in xmake-repo`
- 3 min: `pybind11 failed due to missing unzip and ca-certificates`
- 1 min: `server crashed with 'Read beyond file size' from stale WAL files`
- 1 min: `unzip command not available for package extraction`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
