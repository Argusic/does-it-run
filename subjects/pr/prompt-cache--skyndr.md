# prompt-cache

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/skyndr/prompt-cache, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/run/4976f460-ed00-40b6-bde0-af777a6bb7d3

## Pinned environment

- Project commit: `9fc9025dd148400527d77342c0c8dbd8fa369470`
- Test commit: `9fc9025dd148400527d77342c0c8dbd8fa369470`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 6.2 to 7 minutes
- Methodology: version 1.7, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 2 | 6.2 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/4976f460-ed00-40b6-bde0-af777a6bb7d3) |
| 2 | pass | 100 | 2 | 7 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/d1db1023-74a9-4538-8b33-dd67d3ce657d) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Go 1.24 not pre-installed in container`
- 3 min: `BadgerStore.Get returned nil, nil for missing keys instead of an error , 3 tests failed`

Attempt 2:

- 2 min: `Go 1.24 was not installed in the container`
- 3 min: `Test failures: 3 tests in internal/storage expected errors from Get() for missing keys, but Get() returns (nil, nil) by design`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
