# okf-skills

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/scaccogatto/okf-skills, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/run/e3d0f686-d458-455c-b632-009ea25548ba

## Pinned environment

- Project commit: `68ce7a0c07f66ca9a6b0beb68937d75314d5e8a5`
- Test commit: `68ce7a0c07f66ca9a6b0beb68937d75314d5e8a5`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 2.4 to 3 minutes
- Methodology: version 1.6, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 1 | 2.4 | 0 | 0 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/e3d0f686-d458-455c-b632-009ea25548ba) |
| 2 | pass | 100 | 5.2 | 3 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/46f099b5-814a-49c6-abed-00a5f66a7a11) |

## What was observed on a clean machine

Attempt 2:

- 0.1 min: `pyyaml not installed; externally-managed Python environment blocked system pip`
- 4 min: `mcp SDK not installed; needed for MCP server and tests`
- 1 min: `uv not in PATH; e2e test and Makefile targets failed`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
