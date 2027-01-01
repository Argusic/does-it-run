# homebridge-config-ui-x

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/homebridge/homebridge-config-ui-x, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/homebridge-config-ui-x

## Pinned environment

- Project commit: `bb94ef61d69fac7fe4c412e59397964f22eb6a2a`
- Test commit: `bb94ef61d69fac7fe4c412e59397964f22eb6a2a`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 10.1 to 20.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 8 | 10.1 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/ab000f6a-999f-45bd-9b2d-acebd9543c84) |
| 2 | pass | 100 | 16.5 | 20.2 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/4bab08d5-ab21-489c-bed6-0484e710a195) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `System Node.js v18.19.1 is too old for Angular CLI (needs >=22.22.3)`
- 1 min: `Prebuilt binary for @homebridge/node-pty-prebuilt-multiarch not available for node-v109-linux-x64, falling back to source build`

Attempt 2:

- 3 min: `System Node.js v18.19.1 is incompatible; project requires ^22.12.0.`
- 2 min: `Native binding @rolldown/binding-linux-x64-gnu missing in UI node_modules.`
- 2 min: `Native binding @oxc-parser/binding-linux-x64-gnu missing, causing 'Cannot find native binding' error in Angular build.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
