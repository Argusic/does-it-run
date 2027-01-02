# KnowifyLab/Understand-Anything

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/KnowifyLab/Understand-Anything, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/knowifylab-understand-anything

## Pinned environment

- Project commit: `c52a8315e7e6df3c56cac6313a3d3dd9cbd7900a`
- Test commit: `c52a8315e7e6df3c56cac6313a3d3dd9cbd7900a`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 39.2 to 39.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 25 | 39.2 | 6 | 6 | standard | reviewed on 2027-01-02 | [run](https://argusic.com/run/743c542b-f410-4d53-b086-d6db64ec8aa5) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `pnpm not pre-installed; had to install via npm --prefix ~/.npm-global`
- 2 min: `@understand-anything/skill package not built (dist/ missing) - MCP and query-graph tests fail without it`
- 3 min: `@tailwindcss/oxide-linux-x64-gnu optional native binding not installed by pnpm - dashboard tests crash`
- 5 min: `homepage package requires Node >=22.12.0 (have v18.19.1) - astro build fails`
- 3 min: `viewer build.mjs uses parseArgs which doesn't accept --filter arg passed by pnpm -r build`
- 5 min: `tests/helpers/process.test.mjs flaky test: 'spawn' stops children and grandchildren with 'ignore' stdio - times out when run in parallel with other tests`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
