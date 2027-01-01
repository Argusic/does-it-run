# transfuse

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/s-kris/transfuse, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/transfuse

## Pinned environment

- Project commit: `2b25aab54139f31c0c44cdc28b8ccbd55126d693`
- Test commit: `2b25aab54139f31c0c44cdc28b8ccbd55126d693`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 10.3 to 10.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 12 | 10.3 | 4 | 4 | standard | reviewed on 2026-12-31 | [run](https://argusic.com/run/f6ed61c0-80db-4b53-b1f5-cb225c03684e) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Project pins Blood 0.0.25 but installed compiler is 0.0.27, which requires pin >= 0.0.26`
- 1 min: `package.blood Grant entries missing required 'source:' field for Blood 0.0.27`
- 6 min: `could not start clang (native compile) , Blood ui library requires Clang 16+ for native compilation on Linux`
- 1 min: `Live tests failing because test server was not running in the same shell session`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
