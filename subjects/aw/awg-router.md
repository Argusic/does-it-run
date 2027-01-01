# AWG-Router

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/r-slashslash/AWG-Router, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/awg-router

## Pinned environment

- Project commit: `2d46a6dc04c9820cbcc8c31fcee2d1a99f7bf2b9`
- Test commit: `2d46a6dc04c9820cbcc8c31fcee2d1a99f7bf2b9`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 20.3 to 36.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0 | 36.7 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/10614ddc-23af-405e-80bc-47f12aadc550) |
| 2 | pass | 100 | 0 | 20.3 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/6209a498-022f-4d8e-b651-d999f3a74131) |

## What was observed on a clean machine

Attempt 1:

- 10 min: `test_listens_v4_and_v6 (test_v120): '::1' is not reachable when IPv6 is disabled in the kernel (AF_INET6 socket created but ::1 not reachable)`
- 25 min: `test_process (test_v125_z): asyncio server's wait_closed() blocks on idle TCP connections in Python 3.12.3, causing SIGTERM to take >5s`

Attempt 2:

- `test_listens_v4_and_v6: Cannot assign requested address connecting to ::1 (IPv6 loopback)`
- `test_process: dnsproxy.py subprocess did not terminate within 5s after SIGTERM`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
