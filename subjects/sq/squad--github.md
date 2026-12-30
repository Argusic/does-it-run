# squad

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/github/squad, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/run/4abc378f-0ae4-4826-8248-cfe8815d067d

## Pinned environment

- Project commit: `7b731ec97f35346bdc4fa87c3edaf16b808fc0ae`
- Test commit: `7b731ec97f35346bdc4fa87c3edaf16b808fc0ae`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 41.9 to 53.4 minutes
- Methodology: version 1.8, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 13 | 41.9 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/4abc378f-0ae4-4826-8248-cfe8815d067d) |
| 2 | pass | 100 | 12 | 53.4 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/b0627cbe-5062-4fd3-8254-18ae5a307b29) |
| 3 | pass | 100 | 1 | 45 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/7238662f-70ee-43b4-b79c-d03d5eda9acc) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Node.js v18.19.1 , project requires >=22.5.0`
- `98 tests fail: spawnSync gh ENOENT , GitHub CLI not installed, tests need gh aw compile`
- `84 tests fail: vscode-jsonrpc exports issue in isolated temp dirs (ERR_PACKAGE_PATH_NOT_EXPORTED)`

Attempt 2:

- 2 min: `Node.js 18.19.1 installed but project requires >=22.5.0`
- 1 min: `rolldown optional dependency @rolldown/binding-linux-x64-gnu missing (npm optional dep resolution issue)`
- 1 min: `vitest 5.0.3 required >=22.12.0 but Node.js 22.11.0 was used initially`
- `182 test failures across 25 files (pre-existing issues , compiled workflow integrity contracts and UI spinner tests)`

Attempt 3:

- 0.5 min: `Node.js v18.19.1 was installed; project requires >=22.5.0`
- `gh CLI not available in container; 42 gh-aw workflow tests require it`
- `CLI upgrade tests timeout at 5000ms default in this slow container`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
