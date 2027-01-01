# mintable

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/kevinschaich/mintable, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/mintable

## Pinned environment

- Project commit: `6d6c4255eda1954f94102ee41b92a58516f34922`
- Test commit: `6d6c4255eda1954f94102ee41b92a58516f34922`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 1.8 to 2.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 1.2 | 2.9 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/791c3143-c5e9-43b8-bfa8-837d89bde50d) |
| 2 | pass with mocks | 92 | 5 | 1.8 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/518d8707-2bb3-4a84-916f-b47d7587d135) |

## What was observed on a clean machine

Attempt 1:

- 0.5 min: `TypeScript 3.8.3 fails to compile node_modules from latest @types/minimatch which uses TS syntax not supported in TS 3.8`

Attempt 2:

- 2 min: `TypeScript compilation failed due to modern TS syntax in transitive @types/minimatch/minimatch declarations not parseable by TS 3.8.3`
- 1 min: `First attempt at mintable.jsonc config used JSON5 syntax (unquoted keys, comments) which the jsonc library does not support (it only strips comments from standard JSON)`
- 1 min: `Config schema validation failed: transformer keys must map to valid Transaction property names, and my initial CSV used 'description' instead of 'name' as the header`
- 1 min: `CSV dates in 2024 fell outside the default 2-month lookback window, resulting in 0 transactions exported`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
