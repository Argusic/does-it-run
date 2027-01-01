# daily_stock_analysis

**Verdict: runs.** Argusic Score 90.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/ZhuLinsen/daily_stock_analysis, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/daily-stock-analysis

## Pinned environment

- Project commit: `be148f39ce3be8bc7f9c2d5b0ad77cd31655e78f`
- Test commit: `be148f39ce3be8bc7f9c2d5b0ad77cd31655e78f`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 3; wall time 21.7 to 46.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 72 | 3.5 | 39 | 2 | 0 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/7baf3a9a-5128-46c4-a869-99120704b301) |
| 2 | pass | 100 | 37 | 46.4 | 1 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/569619bb-51a8-4bc3-8785-db1aee2b57a7) |
| 3 | pass | 100 | 5 | 21.7 | 1 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/6eec845f-9c8b-4b36-92fc-795f116845bb) |

## What was observed on a clean machine

Attempt 1:

- `test_fundamental_adapter_contracts: 3 failures due to akshare 1.20.45 API rename (stock_sector_fund_flow_rank -> stock_fund_flow_sector_rank_em) - pre-existing upstream breakage`
- `Web frontend (apps/dsa-web) requires Node >=20.19, only Node 18.19 available - npm ci/lint/build skipped`

Attempt 2:

- 37 min: `akshare 1.20.x renamed stock_individual_fund_flow and stock_sector_fund_flow_rank; adapter and tests hardcoded old names`

Attempt 3:

- 18 min: `akshare v1.20.78 renamed stock_individual_fund_flow to stock_fund_flow_individual_hist_em and stock_sector_fund_flow_rank to stock_fund_flow_sector_rank_em; parameter stock changed to symbol`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
