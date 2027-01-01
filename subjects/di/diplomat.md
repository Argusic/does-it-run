# diplomat

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/WeAreFarmGeek/diplomat, licensed BSD-3-Clause, written in Ruby.

Evidence and recordings: https://argusic.com/subject/diplomat

## Pinned environment

- Project commit: `313f94ff2582c7eb161e2aa775182db10ad14285`
- Test commit: `313f94ff2582c7eb161e2aa775182db10ad14285`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 3.3 to 22.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 2.5 | 3.3 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/74fa997a-5265-416e-9bea-562f8c39ec16) |
| 2 | pass with mocks | 92 | 14 | 22.5 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/0e171f90-4b42-41ba-ac6c-e8218fedbf06) |

## What was observed on a clean machine

Attempt 2:

- 7 min: `Ruby not present in container (required by the project)`
- 2 min: `zlib extension failed to build - missing zlib1g-dev headers`
- 2 min: `psych (YAML parser) extension missing - no libyaml-dev`
- 1 min: `bundler ~> 2.2 constraint incompatible with Ruby 4.x (bundler 4.0.20 is bundled)`
- 1 min: `OpenStruct#key? missing in Ruby 4.x, causing 90/281 RSpec failures`
- 1 min: `Cucumber 5.3.0 incompatible with Ruby 4.x (Hash keyword args)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
