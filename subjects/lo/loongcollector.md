# loongcollector

**Verdict: runs.** Argusic Score 96.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/alibaba/loongcollector, licensed Apache-2.0, written in C++.

Evidence and recordings: https://argusic.com/subject/loongcollector

## Pinned environment

- Project commit: `34f8cea4bdb590158ac60f764ac24d03589d68fc`
- Test commit: `34f8cea4bdb590158ac60f764ac24d03589d68fc`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 2; wall time 30.4 to 87.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | timeout | none | n/a | 87.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/7d155db3-3ea7-4a20-b680-36f5c2340fea) |
| 2 | pass | 96.67 | 29 | 30.4 | 6 | 5 | standard | reviewed on 2026-12-25 | [run](https://argusic.com/run/bb76de6a-a99f-49f5-a15a-2deac2105e4b) |

## What was observed on a clean machine

Attempt 2:

- 8 min: `Go compiler (golang) not installed`
- 3 min: `sudo command not found in container`
- 3 min: `Missing systemd/sd-journal.h C header (go-systemd CGo dependency)`
- 2 min: `ARGUSIC_RUNNER_PROMPT env var with {http_code} pattern broke Go logger format expansion`
- 2 min: `C++ core cannot build without /opt/logtail/deps (requires Docker or root for apt install libjsoncpp-dev libprotobuf-dev etc.)`
- 2 min: `pluginmanager tests hang due to intentional sleep/timeout scenarios in async control`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
