# http

**Verdict: runs.** Argusic Score 73.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/httprb/http, licensed MIT, written in Ruby.

Evidence and recordings: https://argusic.com/run/2de1db2b-aff7-4cae-8095-fe12593b1b41

## Pinned environment

- Project commit: `a210c0adb724b340121cafcbceccd7424e7e25e4`
- Test commit: `a210c0adb724b340121cafcbceccd7424e7e25e4`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 3; wall time 3.2 to 21.3 minutes
- Methodology: version 1.9, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 12 | 21.3 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/2de1db2b-aff7-4cae-8095-fe12593b1b41) |
| 2 | fail | 20 | n/a | 3.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/d3c5d897-7ab8-46e6-851b-0b3a901ef9b9) |
| 3 | pass | 100 | 16 | 15.7 | 2 | 2 | standard | reviewed on 2026-12-30 | [run](https://argusic.com/run/6036914e-5370-4fe8-9a9e-b24eeea53030) |

## What was observed on a clean machine

Attempt 1:

- 4 min: `Ruby not found`
- 1 min: `zlib.h not found (bundler requires zlib)`
- 2 min: `psych native extension not built (RubyGems YAML parser)`
- `Gemfile 'ruby RUBY_VERSION' resolved to 3.4.0.dev, mismatch with runtime 3.4.0`

Attempt 3:

- 12 min: `Ruby not found in container`
- 4 min: `Ruby build failed: missing libffi, libyaml, zlib development headers`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
