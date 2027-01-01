# middleman

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/middleman/middleman, licensed MIT, written in Ruby.

Evidence and recordings: https://argusic.com/subject/middleman

## Pinned environment

- Project commit: `ec3eab8d7540ec474a8ae187bd466fafe8e147ad`
- Test commit: `ec3eab8d7540ec474a8ae187bd466fafe8e147ad`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 12 to 37.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 34 | 37.6 | 5 | 5 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/3dc7a4e4-498f-4ab6-93cc-edffd8777343) |
| 2 | pass | 100 | 28 | 27.1 | 5 | 5 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/052f4242-0ccd-42a2-b0e4-db81d53ded77) |
| 3 | pass | 100 | 12 | 12 | 5 | 5 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/9b968775-4ab7-4c75-84e7-8f97df5ed3d4) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `Ruby not found in container`
- 3 min: `libyaml-0.so.2 missing - native extensions failed to build for psych gem`
- 2 min: `ruby header files not found , mkmf couldn't build native extensions for bigdecimal, racc, etc.`
- 2 min: `rsync not found - fixture setup in RSpec and cucumber tests failed`
- 1 min: `bundler version mismatch , lockfile requires 2.6.2, container had 2.4.19`

Attempt 2:

- 12 min: `Ruby not installed in container`
- 6 min: `Missing libyaml, libffi, zlib native extension dependencies`
- 6 min: `Bundler failed loading zlib extension`
- 1 min: `rsync not found, test fixture helper failed`
- 3 min: `middleman CLI not in PATH`

Attempt 3:

- 6 min: `Ruby not installed in container`
- 1 min: `Missing zlib extension for Ruby (no libz-dev headers)`
- 1 min: `Missing fiddle extension for Ruby (no libffi-dev headers)`
- 1 min: `Missing psych extension for Ruby (no libyaml-dev headers)`
- 2 min: `rsync not installed (needed by test fixtures)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
