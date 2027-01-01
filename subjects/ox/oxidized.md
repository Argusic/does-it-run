# oxidized

**Verdict: runs.** Argusic Score 97.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/ytti/oxidized, licensed Apache-2.0, written in Ruby.

Evidence and recordings: https://argusic.com/subject/oxidized

## Pinned environment

- Project commit: `2cb5053566dfe4141aa02032d2cc8520be63c68a`
- Test commit: `2cb5053566dfe4141aa02032d2cc8520be63c68a`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 3; wall time 10.1 to 18.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 8 | 10.1 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/2ade8bca-e21a-4084-809b-1313721f87fa) |
| 2 | pass | 100 | 18 | 17.8 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/48c46235-1118-4889-af59-d3e11b801553) |
| 3 | pass with mocks | 92 | 18.5 | 18.6 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/3411c9c6-2534-4bd7-bb4e-3cde28124b93) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `Ruby not installed in container`
- 3 min: `charlock_holmes gem requires libicu-dev`

Attempt 2:

- 10 min: `Ruby not installed in container - had to compile from source`
- 5 min: `charlock_holmes native extension failed due to missing ICU headers (libicu-dev). CXXFLAGS from pkg-config not passed to C++ compiler`
- 1 min: `bundle config --without development persisted blocking dev gems`

Attempt 3:

- 6 min: `Ruby 3.2.6 not available in container - had to compile from source`
- 3 min: `ruby zlib extension not built due to missing zlib1g-dev headers`
- 3 min: `bundle install psych gem failed - missing libyaml`
- 4 min: `bundle install charlock_holmes failed - missing libicu-dev`
- 2 min: `lib/oxidized/signals.rb defined Puma::Signal class shadowing Ruby's Signal module, breaking puma's detect.rb`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
