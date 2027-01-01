# browser-tools-mcp

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/AgentDeskAI/browser-tools-mcp, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/browser-tools-mcp

## Pinned environment

- Project commit: `99acee8d02f12f6e64dc7f33608bb34427ce90c7`
- Test commit: `99acee8d02f12f6e64dc7f33608bb34427ce90c7`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 3.2 to 11.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.7 | 11.9 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/ae7bec8c-4552-4e81-84c1-6ba031cf4021) |
| 2 | pass | 100 | 15 | 3.2 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/d19f22c4-96ca-490d-a343-8e08f33ab3c7) |
| 3 | pass | 100 | 5 | 6.6 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/47be7114-82dd-4888-904a-1b2de42b90d5) |

## What was observed on a clean machine

Attempt 1:

- 0.2 min: `Integration test 'still produces a usable client when the connector cannot start' failed because port 1 was not privileged in this container (the test assumed EACCES, but the runner user can bind low ports).`

Attempt 2:

- 2 min: `Node.js version 18.19.1 installed but project requires >=22.19`
- 7 min: `Integration test 'still produces a usable client when the connector cannot start' failed: port 1 is not privileged in this container so bind succeeds`

Attempt 3:

- 2 min: `System Node.js is v18.19.1 but project requires >=22.19`
- 2 min: `Integration test assumed port 1 (privileged) would fail, but container permits binding all ports`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
