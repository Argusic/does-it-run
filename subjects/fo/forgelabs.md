# ForgeLabs

**Verdict: runs.** Argusic Score 96.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/brunnojob/ForgeLabs, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/forgelabs

## Pinned environment

- Project commit: `c039431a200d0d226bf72e40a75507ba5a59ac15`
- Test commit: `c039431a200d0d226bf72e40a75507ba5a59ac15`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 0.9 to 11.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.5 | 0.9 | 0 | 0 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/cb7ef9fb-dec5-4c6c-9762-486431a9bfed) |
| 2 | pass | 93.33 | 0.1 | 11.8 | 6 | 4 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/0074de35-c9cc-4266-9aa4-1e429a2e00e8) |

## What was observed on a clean machine

Attempt 2:

- 0.3 min: `Node.js v18.19.1 below minimum v22.12.0`
- 1 min: `test-forgelab-browser.mjs expected non-existent headings ('Bancada de engenharia', 'Engineering workbench', 'Bancada de ingeniería')`
- 3 min: `public/proofs/index.html missing (gitignored, not built)`
- 1 min: `test-proof-browser.mjs uses 'python' but system has python3`
- `WASM demos require emcc (Emscripten) which needs root`
- `scan mode requires JDK 21, not available`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
