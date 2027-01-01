# terminal-browser

**Verdict: runs.** Argusic Score 70.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/zenbu-labs/terminal-browser, licensed MIT, written in Rust.

Evidence and recordings: https://argusic.com/subject/terminal-browser

## Pinned environment

- Project commit: `2bdf227cceb645fa49de353c6856092937aa6ac3`
- Test commit: `2bdf227cceb645fa49de353c6856092937aa6ac3`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, run with mocked services, real run
- Valid runs: 3; wall time 3.7 to 9.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | 0 | 3.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/0cb3edfc-c3ee-4242-981c-f92fb1f73658) |
| 2 | pass with mocks | 92 | 7 | 9.4 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/200b4875-6c5f-4421-a79c-4f189fff9a6c) |
| 3 | pass | 100 | 9 | 8.6 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/89520e4a-794a-4bfc-a4b5-bb2c2a277b30) |

## What was observed on a clean machine

Attempt 2:

- 1 min: `import.meta.dirname unsupported on Node 18 in pixel postinstall script`
- 1 min: `unzip binary not available in container`
- 1 min: `node:sqlite missing on Node 18 (system Node)`
- `zsh shell-safety test skipped (zsh not installed in container)`

Attempt 3:

- 1 min: `postinstall script failed because Node.js v18 lacked import.meta.dirname`
- 1 min: `unzip not available in container for electron extraction`
- 4 min: `native pixel.node binary not shipped for linux-x64`
- 1 min: `zsh not installed causing shell-safety test failure`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
