# peddler

**Verdict: runs with mocks.** Argusic Score 86 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/lineofflight/peddler, licensed MIT, written in Ruby.

Evidence and recordings: https://argusic.com/subject/peddler

## Pinned environment

- Project commit: `8fe69f6c3227475f2d0603afdc9533419b5296f9`
- Test commit: `8fe69f6c3227475f2d0603afdc9533419b5296f9`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, no run possible
- Valid runs: 2; wall time 6.5 to 19.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 7 | 6.5 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/b9425002-50cc-4601-8899-ef2de4344ed4) |
| 2 | fail | 80 | 19 | 19.7 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/3a7b2179-3603-4ade-8d1b-8d01b7b708be) |

## What was observed on a clean machine

Attempt 1:

- 4 min: `Ruby not found in container`
- 1 min: `zlib extension not compiled into Ruby (needed by rubygems)`
- 1 min: `psych (YAML) extension not compiled into Ruby (needed by rubygems)`
- 1 min: `Generator tests failed: missing selling-partner-api-models checkout`

Attempt 2:

- 15 min: `No Ruby runtime installed in container`
- 5 min: `Missing libyaml-dev, zlib1g-dev, libffi-dev development headers`
- 0.5 min: `Generator tests fail because selling-partner-api-models/ specs not checked out`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
