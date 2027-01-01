# opencrew

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/AlexAnys/opencrew, licensed MIT, written in Shell.

Evidence and recordings: https://argusic.com/subject/opencrew

## Pinned environment

- Project commit: `7937758b701693f8f3577081e74c1ccdb268a660`
- Test commit: `7937758b701693f8f3577081e74c1ccdb268a660`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 13.4 to 25.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 14 | 13.4 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/8fb29fae-7c2d-4c18-8888-9598b1c3a4f3) |
| 2 | pass with mocks | 92 | 25 | 25.3 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/2950b599-f02b-403e-9810-6916c09c9dfe) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `Node 18.19.1 is too old - openclaw requires >=24.16.0`
- 1 min: `npm install -g failed EACCES`
- 1 min: `Config validation: agents.ownership required for multi-agent, session.agentToAgent unrecognized`

Attempt 2:

- 3 min: `Node.js v18.19.1 is incompatible with OpenClaw 2026.12.4 which requires >=24.16.0`
- 2 min: `npm install -g openclaw failed with EACCES permission denied on /usr/local/lib/node_modules`
- 5 min: `OpenClaw config had invalid keys (session.agentToAgent) and missing agents.ownership=explicit`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
