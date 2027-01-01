# UZI-Skill

**Verdict: runs.** Argusic Score 97.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/wbh604/UZI-Skill, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/uzi-skill

## Pinned environment

- Project commit: `650788c54a9b2e042bf7f983f16dbf8d727fce1d`
- Test commit: `650788c54a9b2e042bf7f983f16dbf8d727fce1d`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 3; wall time 9 to 21.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 20 | 21.1 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/58e011f8-fd59-4adb-8400-7766d4212edf) |
| 2 | pass | 100 | 2.5 | 9 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/8ce33be0-2fa9-4f17-86e9-79de92d402eb) |
| 3 | pass | 100 | 4 | 12.3 | 1 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/db0cebbc-db74-407c-bd18-c7819cb55bb1) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Debian externally-managed-environment blocks system-wide pip install`
- 0.5 min: `pytest not pre-installed in venv`
- 10 min: `Lite end-to-end run on 600519.SH timed out on 3/22 fetchers from overseas (4_peers, 12_capital_flow, similar_stocks)`

Attempt 2:

- 0.2 min: `Python externally-managed environment blocked system pip install`
- 0.1 min: `pytest not pre-installed`
- `8 critical self-review items in lite mode (dimensions not fetched) and missing agent_analysis.json`

Attempt 3:

- 1 min: `test_issue90_us_financials_ttm.py used hardcoded dates (2026-05-31) that became stale (>180 days) as of 2026-12-21, causing financial_staleness_warning assertion failure`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
