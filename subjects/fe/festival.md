# festival

**Verdict: runs.** Argusic Score 90 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Obedience-Corp/festival, licensed Apache-2.0, written in Shell.

Evidence and recordings: https://argusic.com/subject/festival

## Pinned environment

- Project commit: `9a1e57363c1b83c39c2d21d45ef6c75047e1e083`
- Test commit: `9a1e57363c1b83c39c2d21d45ef6c75047e1e083`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 2 to 2.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.1 | 2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/0d13223a-cac3-43b5-87f1-36302b4479c0) |
| 2 | pass | 80 | 0.1 | 2.6 | 3 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/97acdd56-3563-4b15-81a9-4f448671bb78) |

## What was observed on a clean machine

Attempt 2:

- `opencode plugin ESM import syntax error under Node.js 18 (pre-existing)`
- `Hugo-built docs not present for doc discovery/onboarding tests (pre-existing)`
- `Go not installed and submodules empty, so Go-based tests/rebuilds unavailable`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
