# decap-cms

**Verdict: runs.** Argusic Score 46.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/decaporg/decap-cms, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/decap-cms

## Pinned environment

- Project commit: `1d5868347d3d8648d7d5f7f59fc1b46595881b29`
- Test commit: `1d5868347d3d8648d7d5f7f59fc1b46595881b29`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 3; wall time 15.2 to 55.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 25 | 18 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/ff7bcca3-25be-4ccb-aeb5-36326ba3aec6) |
| 2 | fail | 20 | n/a | 15.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/a042ccff-537d-4c6c-b82c-862657957deb) |
| 3 | fail | 20 | n/a | 55.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/c6e9aac0-79b0-4190-8f43-84148a419d59) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `pnpm not found in PATH; npm install -g failed due to /usr/local permissions`
- 5 min: `clean-stack@5.2.0 overridden in pnpm-workspace.yaml but is ESM-only; aggregate-error@3.1.0 (Cypress dep) uses require('clean-stack'), causing ERR_REQUIRE_ESM in Cypress postinstall`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
