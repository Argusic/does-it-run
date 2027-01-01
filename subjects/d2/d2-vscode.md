# d2-vscode

**Verdict: runs with mocks.** Argusic Score 56 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/d2lang/d2-vscode, licensed BSD-3-Clause, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/d2-vscode

## Pinned environment

- Project commit: `23346fb575b1eb309b75a331315d4424e99a2fb1`
- Test commit: `23346fb575b1eb309b75a331315d4424e99a2fb1`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, no run possible
- Valid runs: 2; wall time 4.4 to 7.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 7 | 7.6 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/bc9b71d8-4253-4ff4-965c-ccf859947b46) |
| 2 | fail | 20 | n/a | 4.4 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/0da72fc5-a28f-4887-b02d-1480c6a706f8) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `yq (YAML-to-JSON converter) not available for regenerating syntax grammar from YAML source`
- 1.5 min: `@vscode/vsce 4.x requires Node.js >=20, system Node is 18`
- 0.5 min: `vsce deps (undici) require File global not available in Node 18`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
