# intent

**Verdict: runs.** Argusic Score 86 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/intent-hq/intent, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/intent

## Pinned environment

- Project commit: `39e2b86821f3ebbc5be85c52437f8440669a4fd4`
- Test commit: `39e2b86821f3ebbc5be85c52437f8440669a4fd4`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 54.1 to 70.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 10 | 70.9 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/d910bf39-b314-45ce-a2cf-2e94041b02eb) |
| 2 | pass with mocks | 72 | 47 | 54.1 | 3 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/a72e3b1d-d95d-480e-9243-ac60d4c87dde) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `bootstrap-dev-host failed because Node 24 and system packages (gh, shellcheck) require root for apt-get`
- 2 min: `ACP callback fixture requires Node v24.21.0 but the build used v24.22.3`
- 1 min: `make test-intentd rebuilds all crates into a separate target directory, exceeding the time budget`

Attempt 2:

- `Node.js v18.19.1 is too old for the cloudlands-fe frontend (needs ^22.22.2 || ^24.15.0 || >=26); cannot install newer Node without root`
- `Full nextest workspace test run OOM-killed on this container (memory exhaustion during test binary compilation)`
- `intent-acp tests need INTENT_ACP_CALLBACK_ADAPTER_FIXTURE fixture env var (set by make test/make test-select)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
