# homelable

**Verdict: runs.** Argusic Score 73.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Pouzor/homelable, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/homelable

## Pinned environment

- Project commit: `d656a6a07f4a89c637bbfe285ab7d5a8573823aa`
- Test commit: `d656a6a07f4a89c637bbfe285ab7d5a8573823aa`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 3; wall time 49.8 to 79.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 49.8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/8f0d5077-b225-4aa9-ab8d-c3082e952e17) |
| 2 | pass | 100 | 1 | 57.6 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/d51c6e9e-6c85-41fe-8cba-7657ccbb9cdc) |
| 3 | pass | 100 | 2 | 79.1 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/4f361831-ed52-4087-9bc8-fef417ae6e9a) |

## What was observed on a clean machine

Attempt 2:

- 1 min: `MCP_API_KEY env var in .env.example is not declared in Settings model, causing pydantic ValidationError on startup`

Attempt 3:

- 3 min: `Node.js 18 (system default) too old for Vite 7/React 19 which require Node.js 20.19+, causing frontend build failure with @tailwindcss/oxide native binding missing`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
