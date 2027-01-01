# canonry

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Canonry/canonry, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/canonry

## Pinned environment

- Project commit: `bd245fdfebf871aed492ec7e4d2d4204db76cfc0`
- Test commit: `bd245fdfebf871aed492ec7e4d2d4204db76cfc0`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 18.7 to 47.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 17 | 18.7 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/f97704dd-ee7b-4354-a48d-dc0011d636cc) |
| 2 | pass | 100 | 47 | 47.2 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/9600cfa0-ad5f-4dd8-867c-f1ef1c9dbb3b) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `pnpm not found in container`
- 3 min: `Node v18.19.1 too old (requires >=26.12.1)`
- 1 min: `.npmrc prefix setting conflicted with nvm`
- `sqlite3 CLI binary not found, 2 tests skip`

Attempt 2:

- 3 min: `System Node.js v18.19.1 is unsupported; project requires >=22.23.4`
- 1 min: `pnpm not available with the new Node`
- 1 min: `canonry serve failed with 'Config not found'`
- `21 test failures out of a large suite: db tests need sqlite3 system binary (not installed, no root), api-host-probe TLS fails in sandbox, sentiment-boundaries times out, worker OOM SIGKILL`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
