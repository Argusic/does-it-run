# financial-services

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/anthropics/financial-services, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/financial-services

## Pinned environment

- Project commit: `18162e3e891fc005e5e44523e392e73a1a202da8`
- Test commit: `18162e3e891fc005e5e44523e392e73a1a202da8`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 2.2 to 2.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 12 | 2.2 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/cbc66ea3-0494-4d26-a051-e55deec97890) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `check.py failed: 3 bundled skills in meeting-prep-agent missing vertical-plugins sources (client-report, client-review, investment-proposal)`
- 2 min: `deploy-managed-agent.sh uses macOS-specific mktemp -t prefix syntax incompatible with Linux GNU coreutils`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
