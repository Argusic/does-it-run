# project-raven

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Laxcorp-Research/project-raven, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/project-raven

## Pinned environment

- Project commit: `692cd17606e9f2d0063e2c32c9e250eaa5f60ddc`
- Test commit: `692cd17606e9f2d0063e2c32c9e250eaa5f60ddc`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 3.4 to 6.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 3.4 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/01be22b5-33b5-4723-9882-058f9271fa6e) |
| 2 | pass | 100 | 7 | 6.8 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/3a2d9e70-77fb-487d-91aa-21f4a0eb48df) |

## What was observed on a clean machine

Attempt 2:

- 2 min: `Node.js version 18.19.1 required >=22.12.0`
- `Electron sandbox requires suid chrome-sandbox in container`
- 3 min: `GPU process not usable in container , Electron 40.x fatal abort on Linux without GPU`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
