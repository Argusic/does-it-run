# ThorsAnvil

**Verdict: runs.** Argusic Score 95.1 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Loki-Astari/ThorsAnvil, licensed MIT, written in C++.

Evidence and recordings: https://argusic.com/subject/thorsanvil

## Pinned environment

- Project commit: `679f2c1136293f0275a87f7a718c161aa085ee20`
- Test commit: `679f2c1136293f0275a87f7a718c161aa085ee20`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 35.8 to 44.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 30 | 44.9 | 8 | 8 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/d6fd180d-f55b-4586-8e4b-b95971722793) |
| 2 | pass with mocks | 90.18 | 36 | 35.8 | 11 | 10 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/16787571-d874-4302-8803-cf20710be489) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Missing magic_enum.hpp header - project dependency not installed`
- 3 min: `Missing libyaml - required for YAML serialization`
- 2 min: `Missing libsnappy - required for compression support`
- 2 min: `Missing libz (zlib.h) - required for compression`
- 3 min: `Missing libevent - required for async IO event loop`
- 5 min: `Missing Boost >= 1.70 with coroutine2 support - required by Nisse`
- 2 min: `libyaml and libsnappy built without -fPIC causing shared library link failures`
- 5 min: `NisseBolt Slack test binary missing boost_context at link time due to -L path not including boost`

Attempt 2:

- 2 min: `Submodules not initialized`
- 1 min: `vera++ static analysis tool not found`
- 1 min: `magic_enum.hpp not found`
- 5 min: `Missing dev packages (libyaml, libsnappy, zlib1g, libevent, boost 1.83)`
- 3 min: `--with-boost not propagated to Nisse/Mug sub-configures`
- 1 min: `Boost 1.83 __NR_map_shadow_stack macro redefinition on kernel 6.8`
- 1 min: `libevent .so symlinks dangling (only .a available)`
- 1 min: `libsnappy .so dangling symlink`
- `make install fails without root`
- 1 min: `ThorsSlack coverage threshold too low for header-only code`
- 1 min: `ThorsMongo tests need MongoDB server`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
