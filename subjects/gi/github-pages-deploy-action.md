# github-pages-deploy-action

**Verdict: runs.** Argusic Score 87.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/JamesIves/github-pages-deploy-action, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/github-pages-deploy-action

## Pinned environment

- Project commit: `8fd6702fce085de3b0afba6ffc90602776d25e80`
- Test commit: `8fd6702fce085de3b0afba6ffc90602776d25e80`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run, no run possible
- Valid runs: 3; wall time 2.4 to 9.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 82 | 3 | 5.2 | 2 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/d0c43d59-e3b4-416a-8ce6-781bcdc057d0) |
| 2 | pass | 100 | 12 | 9.7 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/82930407-ff81-41fd-b651-e498df1de56f) |
| 3 | fail | 80 | 5 | 2.4 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/991a6888-7a05-4a04-932e-7f9bcde8fc75) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Node.js v18.19.1 present but project requires v24.13.0`
- `rsync not found (no root to install package)`

Attempt 2:

- 2 min: `Node.js version mismatch , package requires v24.13.0 but container had v18.19.1`
- 4 min: `rsync binary not found , the action depends on rsync for deployment, and /usr/bin/rsync is not available in the container`

Attempt 3:

- 3 min: `rsync binary not found in container`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
