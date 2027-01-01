# streamcore-server

**Verdict: runs with mocks.** Argusic Score 86 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/streamcoreai/streamcore-server, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/streamcore-server

## Pinned environment

- Project commit: `71878ec29ad017f688565ae123f84f1d9da662ab`
- Test commit: `71878ec29ad017f688565ae123f84f1d9da662ab`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 4.5 to 4.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 5 | 4.9 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/2f30fd3b-6190-4576-a248-37e4b037bfdc) |
| 2 | pass with mocks | 80 | 2.7 | 4.5 | 5 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/843d22bf-eda3-4df0-a227-75aab6d82fe6) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Go 1.25 was not installed in the container`
- `4 plugins (gmail, math-calculate, time-get, weather-get) failed to load due to missing SDK packages (@streamcore/plugin, streamcoreai_plugin, and EACCES on /work/plugin-sdk)`

Attempt 2:

- 0.5 min: `Go toolchain not installed`
- `Plugin npm dependencies missing (gmail, math-calculate TS plugins need @streamcore/plugin)`
- `Plugin Python dependencies missing (time-get needs streamcoreai_plugin)`
- `weather-get plugin EACCES on /work/plugin-sdk`
- `RAG supabase placeholder URL unresolvable`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
