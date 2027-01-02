# agency-agents

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/msitarzewski/agency-agents, licensed MIT, written in Shell.

Evidence and recordings: https://argusic.com/subject/agency-agents

## Pinned environment

- Project commit: `fd23acfd643df79c208da537d94a2ba7afc1fe6a`
- Test commit: `fd23acfd643df79c208da537d94a2ba7afc1fe6a`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 20.2 to 20.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0 | 20.2 | 1 | 1 | standard | reviewed on 2027-01-01 | [run](https://argusic.com/run/60849d4a-c20b-41ac-ad87-22e3a0964795) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `python3 PyYAML module missing (needed by test-convert-outputs.sh for YAML strict parsing)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
