# dembrandt

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/dembrandt/dembrandt, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/dembrandt

## Pinned environment

- Project commit: `e1765fa776005bf3abab245e00df03aab18fd358`
- Test commit: `e1765fa776005bf3abab245e00df03aab18fd358`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 6.6 to 15.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 8 | 8.4 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/bc06443a-26b1-43a9-aa2e-bc684731b848) |
| 2 | pass | 100 | 2 | 6.6 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/aa9afc7b-a9b5-425e-bdb1-97caaa684348) |
| 3 | pass | 100 | 15 | 15.6 | 4 | 4 | standard | reviewed on 2026-12-27 | [run](https://argusic.com/run/b65bd541-98d6-4b83-81f9-2624889c8bc6) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Node.js v18.19.1 is installed but dembrandt requires Node.js >=20`

Attempt 2:

- 4 min: `Node.js 18.19.1 present but project requires Node.js 20+`
- 6 min: `Playwright browser binaries missing (Executable doesn't exist at chromium_headless_shell-1248)`

Attempt 3:

- 2 min: `Node.js v18.19.1 does not meet requirement of >=20.0.0`
- 3 min: `'@tailwindcss/oxide-linux-x64-gnu' optional native binary not installed on initial npm install`
- `Playwright headless-shell browser tests skipped: missing system dependencies (chromium_headless_shell) could not be auto-installed with '--with-deps' (no root)`
- `npm engine warnings for commander@15.0.0 (needs >=22.12.0) and string-width@8.2.2 (needs >=20)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
