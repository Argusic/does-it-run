# claudus

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/HHAKOBIAN/claudus, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/claudus

## Pinned environment

- Project commit: `bfc231fd83bafb62be42f8f79bae63ab3f1b51d8`
- Test commit: `bfc231fd83bafb62be42f8f79bae63ab3f1b51d8`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 13.5 to 13.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 11 | 13.5 | 2 | 2 | standard | reviewed on 2026-12-31 | [run](https://argusic.com/run/801c41ee-6f8d-4c81-a8e7-43a1665a61cb) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Node.js 18 installed, project requires >=22`
- 2 min: `Electron chrome-sandbox not SUID in container, spawned app instances crashed`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
