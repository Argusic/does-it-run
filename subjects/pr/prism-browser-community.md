# Prism-Browser-Community

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/DFarm6/Prism-Browser-Community, licensed NOASSERTION, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/prism-browser-community

## Pinned environment

- Project commit: `7cb7c57994142758789468b37f0e8b17d2c279c0`
- Test commit: `7cb7c57994142758789468b37f0e8b17d2c279c0`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 2.5 to 3.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 3.5 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/68e578a9-f0fd-4ed9-9dc2-3ebba3d7011f) |
| 2 | pass | 100 | 2 | 2.5 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/ca03cc4e-792d-4ff6-9bb9-a619a8c6af13) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Node.js v18.19.1 installed but project requires Node 22+`

Attempt 2:

- 1 min: `Node.js v18.19.1 installed but project requires Node.js 22+`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
