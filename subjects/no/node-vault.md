# node-vault

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/nodevault/node-vault, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/node-vault

## Pinned environment

- Project commit: `bd429e885926d2599d4ac8edef41ea5335587ca2`
- Test commit: `bd429e885926d2599d4ac8edef41ea5335587ca2`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 1.1 to 3.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 0.5 | 3.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/c327fefd-49a1-4b27-875e-205e3cc18c6f) |
| 2 | pass with mocks | 92 | 0.08 | 1.1 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/489beb08-9296-41b1-b22b-297afd320244) |

## What was observed on a clean machine

Attempt 2:

- 2 min: `Integration tests (init, status) failed because no Vault server was running on 127.0.0.1:8200`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
