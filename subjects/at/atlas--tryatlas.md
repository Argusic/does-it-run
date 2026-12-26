# atlas

**Verdict: runs.** Argusic Score 79.4 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/tryatlas/atlas, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/run/0fb8100d-2783-45ef-bc30-c2da47e2ff1c

## Pinned environment

- Project commit: `ccac90f499f92b25bb0132305195ee3eeef9f6cf`
- Test commit: `ccac90f499f92b25bb0132305195ee3eeef9f6cf`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 3; wall time 18.1 to 49.8 minutes
- Methodology: version 1.7, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 4 | 18.1 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/0fb8100d-2783-45ef-bc30-c2da47e2ff1c) |
| 2 | fail | 45 | 12 | 20.7 | 4 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/2c8eed4c-2e68-4987-903a-4f1acbd91af0) |
| 3 | pass | 93.33 | 49.5 | 49.8 | 3 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/517cf249-01ea-4672-9b90-0a65da45e9cf) |

## What was observed on a clean machine

Attempt 1:

- 4 min: `System Node.js v18.19.1 is too old , bun 1.4.4 reports Node 18 compat, and vitest 5 / rolldown need 'styleText()' from node:util (Node 21+)`
- 1 min: `Shallow git clone (no 'fetch-depth: 0') caused vendor-licensing.test.ts to fail`
- `dist/ directory had improper 0644 permissions (no execute bit), blocking rolldown output`
- 5 min: `The Tauri app (src-tauri) and its dependent crates cannot build on this Linux system , libwebkit2gtk-4.1-dev, libgtk-3-dev and friends are missing and cannot be installed (no root)`

Attempt 2:

- `WebKit2GTK 4.1 dev headers not installed: 'pkg-config --libs --cflags glib-2.0 >= 2.70' fails; 'libwebkit2gtk-4.1-dev', 'libgtk-3-dev', 'libayatana-appindicator3-dev', 'librsvg2-dev', 'patchelf' are all absent`
- 4 min: `Node 18.19.1 (system default) too old for vitest/rolldown , vitest requires 'node:util.styleText' export (Node >= 21)`
- 2 min: `Bun requires unzip for installer script`
- `Vendor licensing test fails: shallow clone has no git history for 'git ls-tree'`

Attempt 3:

- `libwebkit2gtk-4.1-dev not installed (no root) - Tauri app binary cannot be built on Linux`
- 5 min: `Node.js system version (18.19.1) too old for vitest's rolldown dependency which needs node:util.styleText from Node 21.7+- used manually installed Node 26.0.0`
- 3 min: `Bun install script required unzip which wasn't available`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
