# AiSOC

**Verdict: runs.** Argusic Score 93.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/beenuar/AiSOC, licensed AGPL-3.0, written in Python.

Evidence and recordings: https://argusic.com/subject/aisoc

## Pinned environment

- Project commit: `f0e8fec9db8ebe56751bc9ddcd7d0bb997a7e8af`
- Test commit: `f0e8fec9db8ebe56751bc9ddcd7d0bb997a7e8af`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 3; wall time 4.9 to 13.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 88 | 28 | 11.2 | 5 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/c44bcbde-de75-4924-af72-ce4010c9664f) |
| 2 | pass | 100 | 31 | 13.6 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/a6a42336-1986-4745-831a-ebe814143fdb) |
| 3 | pass with mocks | 92 | 20 | 4.9 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/5d13fc58-52b2-47c7-aa8c-f2c4953dc737) |

## What was observed on a clean machine

Attempt 1:

- `Docker is not installed (no root access) - cannot run make up / make smoke / full stack`
- `Node.js v18.19.1 below >=20.0.0 requirement - vitest test runner fails for TS packages (aisoc-lite, report-card, sdk-ts)`
- 2 min: `Python PEP 668 blocks system-wide pip install - needed venv workaround`
- 1 min: `pnpm not pre-installed (npm -g install needed)`
- `aisoc-ueba service hatchling metadata generation fails (missing packages directive)`

Attempt 2:

- 1 min: `Missing aiosqlite dependency in API service`
- 1 min: `Missing cryptography dependency in fusion service`
- 1 min: `Missing respx dependency in actions service`
- 5 min: `_lucene_match in rule_engine.py doesn't handle wildcards from pySigma`

Attempt 3:

- `Docker/docker-compose not available in container - main deployment path (make up) not viable`
- 1 min: `aisoc-benchmark tests failed on async tests (missing pytest-asyncio in dev deps)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
