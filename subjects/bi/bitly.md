# bitly

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/philnash/bitly, licensed MIT, written in Ruby.

Evidence and recordings: https://argusic.com/subject/bitly

## Pinned environment

- Project commit: `3fb9585c255819028b670ec2a6353e3bf91c4ad1`
- Test commit: `3fb9585c255819028b670ec2a6353e3bf91c4ad1`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 10.4 to 10.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 25 | 10.5 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/c87909e9-0f84-4a83-9649-e14212743a51) |
| 2 | pass | 100 | 28 | 10.4 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/133cb8e1-99de-430b-9d16-87fe98e33b57) |

## What was observed on a clean machine

Attempt 1:

- 12 min: `No Ruby interpreter in container`
- 3 min: `Native extensions failed: mkmf can't find ruby.h (no ruby-dev headers)`
- 3 min: `psych.so missing libyaml-0.so.2 / readline.so missing libncurses.so.6`
- 4 min: `OAuth access_token under WebMock: faraday-net_http 3.5.0 incompatible with webmock 3.7.6 (wrong number of arguments (given 2, expected 1))`

Attempt 2:

- 18 min: `Ruby not installed in container`
- 6 min: `zlib extension failed: zlib.h not found, libz.a not built with -fPIC`
- 1 min: `Bundler version mismatch: gemspec requires ~> 2.0 but Bundler 4.1.1 was installed`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
