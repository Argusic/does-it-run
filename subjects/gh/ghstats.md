# ghstats

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/vladkens/ghstats, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/ghstats

## Pinned environment

- Project commit: `42e181785ed05ebf20b2da25f247a9d855e49df0`
- Test commit: `42e181785ed05ebf20b2da25f247a9d855e49df0`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 6.5 to 7.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 3 | 6.5 | 0 | 0 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/06f39cbc-612e-43de-a188-0a16b681044c) |
| 2 | pass with mocks | 92 | 8 | 7.1 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/1faba782-e1c5-4cfb-8b57-e2c1032ea9cd) |

## What was observed on a clean machine

Attempt 2:

- 1 min: `Rust toolchain not installed in container`
- 3 min: `GitHub API base URL hardcoded, cannot use mock server`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
