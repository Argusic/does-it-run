# cc-multi-cli-plugin

**Verdict: runs with mocks.** Argusic Score 86 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/greenpolo/cc-multi-cli-plugin, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/cc-multi-cli-plugin

## Pinned environment

- Project commit: `e50a70a45ba741895602f0b8961bf1678e89ccde`
- Test commit: `e50a70a45ba741895602f0b8961bf1678e89ccde`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, run with mocked services
- Valid runs: 2; wall time 2.2 to 4.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 80 | 15 | 2.2 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/8ecaf1aa-f3ea-4e4a-af9d-c5c3b499053e) |
| 2 | pass with mocks | 92 | 35 | 4.1 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/77507969-00e5-4bb7-8454-c9b44f16f7ac) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `Node.js v18.19.1 is too old; project requires >=24.12`

Attempt 2:

- 5 min: `Node.js v18.19.1 below required v24.12+`
- 2 min: `npm audit: 2 vulnerabilities (smol-toml moderate, zod high) in transitive deps`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
