# pomerado

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Pomerado/pomerado, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/pomerado

## Pinned environment

- Project commit: `de16a456d726c1dd074e6c750d198bbfac47e468`
- Test commit: `de16a456d726c1dd074e6c750d198bbfac47e468`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 31.8 to 49 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 5 | 49 | 3 | 3 | standard | reviewed on 2026-12-26 | [run](https://argusic.com/run/b333586c-5a99-42db-8a4d-58aef6020912) |
| 2 | pass | 100 | 32 | 31.8 | 1 | 1 | standard | reviewed on 2026-12-27 | [run](https://argusic.com/run/3935cb70-081e-43e0-a142-44da2eafca52) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Node v18.19.1 is too old (needs >=24.21.0 <25)`
- 1 min: `Corepack and pnpm were not available`
- 25 min: `Full unit test suite hangs in a single vitest 5.0.5 invocation with parallel workers`

Attempt 2:

- 1 min: `Node v18.19.1 was installed but project requires Node >=24.21.0`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
