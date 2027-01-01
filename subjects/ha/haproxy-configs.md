# HAProxy-configs

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/HariSekhon/HAProxy-configs, licensed MIT, written in Shell.

Evidence and recordings: https://argusic.com/subject/haproxy-configs

## Pinned environment

- Project commit: `df324360a355f2c793c66edce93ee99f4d23978f`
- Test commit: `df324360a355f2c793c66edce93ee99f4d23978f`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 3.9 to 8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 15 | 8 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/e5efc499-3076-4a5c-b655-62fc2ff6c483) |
| 2 | pass | 100 | 4 | 3.9 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/141e39c1-de09-402d-8866-cf0b32af3215) |

## What was observed on a clean machine

Attempt 1:

- 10 min: `haproxy binary not found on system`
- 5 min: `check-ssl keyword not recognized in configs (HAProxy built without SSL)`
- 2 min: `bc command not found, preventing HAProxy version check`

Attempt 2:

- 2 min: `HAProxy not installed in container`
- 0.5 min: `bc command not found, required by test script`
- 0.5 min: `bash-tools git submodule not initialized`
- 1 min: `hadoop-httpfs.cfg: PCRE2 regex with unescaped { } metacharacters invalid in HAProxy 2.8`
- 1.5 min: `smtp-ssl.cfg: 'check-ssl' keyword invalid (HAProxy built without SSL)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
