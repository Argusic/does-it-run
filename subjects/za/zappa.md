# Zappa

**Verdict: runs with mocks.** Argusic Score 68 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/zappa/Zappa, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/zappa

## Pinned environment

- Project commit: `e9ecb1feea14974f7bd76a908ca22ba1c9860d36`
- Test commit: `e9ecb1feea14974f7bd76a908ca22ba1c9860d36`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, run with mocked services
- Valid runs: 3; wall time 28.6 to 39.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 39.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/821b259a-2e45-4e4d-b8da-09d6c958ded8) |
| 2 | pass with mocks | 92 | 1.5 | 37.1 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/da8c1547-d0fa-4b41-a538-0f5afaf3ecb9) |
| 3 | pass with mocks | 92 | 0.5 | 28.6 | 3 | 3 | standard | reviewed on 2026-12-28 | [run](https://argusic.com/run/484253b6-b877-43c3-ab92-d181bad865c7) |

## What was observed on a clean machine

Attempt 2:

- 2 min: `VIRTUAL_ENV not set causes Path(None) TypeError in test_copy_editable_packages before skip check runs`
- 5 min: `Zappa.__init__ with load_credentials=True creates 16 boto3 clients, each taking ~2s for endpoint resolution, causing 30s+ hangs without real AWS or per-service placebo data`

Attempt 3:

- 20 min: `Botocore IMDS timeout: boto3 client creation for apigateway (and other services) hangs for 60s when no AWS credentials are configured because botocore tries the IMDS endpoint (169.254.169.254) which is unreachable`
- `test_load_credentials fails: test expects profile region to override AWS_DEFAULT_REGION env var, but boto3 uses the env var`
- `test_slim_handler fails: IndexError because git tags list is empty (shallow clone / detached HEAD)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
