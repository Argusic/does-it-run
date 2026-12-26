# typist

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Doist/typist, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/run/2e9e821e-9c9d-4f8d-bd09-4aead0990309

## Pinned environment

- Project commit: `01b558aadfd4d96e44a7a27dc4813992be6097e9`
- Test commit: `01b558aadfd4d96e44a7a27dc4813992be6097e9`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 1.3 to 1.5 minutes
- Methodology: version 1.7, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0 | 1.3 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/2e9e821e-9c9d-4f8d-bd09-4aead0990309) |
| 2 | pass | 100 | 2 | 1.5 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/8928c40d-4b90-48ae-9163-bd6970076a43) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Node.js v18.19.1 in container, project requires >= 24.13.0`

Attempt 2:

- 2 min: `System Node.js v18.19.1 is too old (requires >= 24.13.0). npm install failed with EBADENGINE on @asamuzakjp/css-color requiring node ^22.22.2 || ^24.15.0 || >=26.0.0.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
