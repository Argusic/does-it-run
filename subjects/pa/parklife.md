# parklife

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/benpickles/parklife, licensed MIT, written in Ruby.

Evidence and recordings: https://argusic.com/subject/parklife

## Pinned environment

- Project commit: `022b3ea7b91721489dbebafeef251162cc5162da`
- Test commit: `022b3ea7b91721489dbebafeef251162cc5162da`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 4.3 to 8.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 22 | 4.3 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/7a0a45a3-df3f-4720-b671-c9214c40b98b) |
| 2 | pass | 100 | 20 | 8.9 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/0e73ca06-be97-4eea-b30b-17763341cfad) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `Ruby not installed in container`
- 2 min: `Missing libyaml-0.so.2 for psych.so (gem command)`
- 2 min: `Missing ruby header files for native gem extensions`
- 3 min: `Test failure: Thor set_color returns plain text due to TERM=dumb and NO_COLOR=1 env`

Attempt 2:

- 6 min: `No Ruby interpreter in container (Ubuntu 24.04, no ruby installed)`
- 2 min: `libyaml-0-2 shared library missing, blocking rubygems config_file loading`
- 5 min: `ruby-dev headers missing, native extension gems (json, prism, racc, rubocop) failed to compile`
- 4 min: `Failed to 'bundle install' due to rubocop native deps not compiling`
- 1 min: `Test env had NO_COLOR=1 TERM=dumb causing one colour test to fail`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
