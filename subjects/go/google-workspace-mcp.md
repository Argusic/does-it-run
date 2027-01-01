# google_workspace_mcp

**Verdict: runs.** Argusic Score 90.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/taylorwilsdon/google_workspace_mcp, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/google-workspace-mcp

## Pinned environment

- Project commit: `ed70fb9068231ee13484bc2d53bdde2451e34d31`
- Test commit: `ed70fb9068231ee13484bc2d53bdde2451e34d31`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 3; wall time 1.4 to 30.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 72 | 2 | 30.8 | 1 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/15676ab7-82a8-4653-a25d-ada5d944ff82) |
| 2 | pass | 100 | 0.5 | 4.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/b5467bf5-afe9-4961-8eb7-c3bf07bbb693) |
| 3 | pass | 100 | 3.4 | 1.4 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/bf1b0479-cd7f-40fc-b9ea-4c23d0b83837) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `25 tests in test_contacts_integration.py fail when run after other test files due to shared module-level state (pass 242/242 in isolation)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
