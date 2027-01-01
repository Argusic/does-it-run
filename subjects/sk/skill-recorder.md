# skill-recorder

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/microsoft/skill-recorder, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/skill-recorder

## Pinned environment

- Project commit: `b05d59036182e897e1a60e90651e775cf5f97e8d`
- Test commit: `b05d59036182e897e1a60e90651e775cf5f97e8d`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 2.9 to 4.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 2.9 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/370b164d-2058-48a4-86a4-59febb4e1a40) |
| 2 | pass | 100 | 1.5 | 4.8 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/230ef19e-ceba-46a9-ac40-e1040811da2c) |
| 3 | pass | 100 | 1 | 2.9 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/6a769d05-cacd-4c69-bf18-4bb183bec782) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `System Node.js was v18 but project requires >=24.19.0`
- `Electron SUID sandbox helper not running as root (expected in container)`

Attempt 2:

- 0.5 min: `Electron chrome-sandbox SUID sandbox helper not configured correctly (cannot chown to root without privileges)`

Attempt 3:

- 1 min: `System Node.js v18.19.1 below project requirement (>=24.19.0)`
- 1 min: `System npm v9.2.0 below project requirement (>=11.17.0)`
- `Electron SUID sandbox helper not configured (expected in container)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
