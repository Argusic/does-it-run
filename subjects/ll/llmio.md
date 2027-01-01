# llmio

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/atopos31/llmio, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/llmio

## Pinned environment

- Project commit: `3919f3385eb372911d8b91e8b025b26d9473491e`
- Test commit: `3919f3385eb372911d8b91e8b025b26d9473491e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 4.7 to 16.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 10.2 | 16.3 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/242a78db-bb8c-43be-af52-386a8d413336) |
| 2 | pass | 100 | 8 | 4.7 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/ed10ea13-1853-4c17-8a12-3119acb131cc) |

## What was observed on a clean machine

Attempt 1:

- 1.5 min: `Go binary not found in PATH`
- 0.5 min: `pnpm not found`
- 0.3 min: `Go build failed: pattern webui/dist: no matching files found`
- 4 min: `pnpm ERR_PNPM_IGNORED_BUILDS for @swc/core, esbuild, @tailwindcss/oxide`
- 1 min: `npm install failed due to peer dependency conflicts`

Attempt 2:

- 2 min: `Go compiler (golang-go) not installed in container`
- 3 min: `Frontend dist/ directory missing , go:embed pattern webui/dist had no matches`
- 1 min: `pnpm not found in container`
- 1 min: `pnpm ERR_PNPM_IGNORED_BUILDS , @swc/core, @tailwindcss/oxide, esbuild blocked`
- `Node.js v18.19.1 below minimum ^20.19.0 required by react-router-dom, vite`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
