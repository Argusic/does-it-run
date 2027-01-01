# anysearch-skill

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/anysearch-ai/anysearch-skill, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/anysearch-skill

## Pinned environment

- Project commit: `9b91ee215164de60d61c7d63789c891a1948b039`
- Test commit: `9b91ee215164de60d61c7d63789c891a1948b039`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 0.8 to 1.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2.2 | 1.8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/e4fd31ca-ddb8-43fb-9678-a02b83e40e19) |
| 2 | pass | 100 | 3 | 0.8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/e685a4a2-2437-4e57-b35a-6afff9891004) |
| 3 | pass | 100 | 2 | 1.3 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/ccc27c89-16c1-4679-b784-510085b7a8a6) |

## What was observed on a clean machine

Attempt 3:

- 2 min: `pip install failed: externally-managed-environment (Debian PEP 668)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
