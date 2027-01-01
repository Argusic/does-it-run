# obsidian-mind

**Verdict: runs.** Argusic Score 97.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/breferrari/obsidian-mind, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/obsidian-mind

## Pinned environment

- Project commit: `af615d100a1d04561409ab9a1e71e615efa1d87b`
- Test commit: `af615d100a1d04561409ab9a1e71e615efa1d87b`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 3; wall time 2.4 to 71.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 4 | 3.4 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/f0749bb9-7368-4b0d-8ad4-e44acdff44f2) |
| 2 | pass | 100 | 45 | 71.3 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/0653c479-0e75-4734-88c7-1b784eb897d0) |
| 3 | pass with mocks | 92 | 0 | 2.4 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/5a5ccf89-c5c3-45d9-93de-30185c7c16c2) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Node v18.19.1 lacks --experimental-strip-types required by TypeScript hook scripts`

Attempt 2:

- 30 min: `npm root -g subprocess took 3+ seconds to fail, causing integration test timeouts in subprocess-based hook tests`
- 10 min: `@tobilu/qmd v2.8.3 exports-only package.json causes require.resolve() to fail for ./dist/cli/qmd.js subpath and for the package root (no exports main)`

Attempt 3:

- 3 min: `Node v18.19.1 does not support --experimental-strip-types (requires >=22)`
- 2 min: `QMD (@tobilu/qmd) requires Node >=20 and fails to install`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
