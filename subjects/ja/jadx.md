# jadx

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/skylot/jadx, licensed Apache-2.0, written in Java.

Evidence and recordings: https://argusic.com/subject/jadx

## Pinned environment

- Project commit: `aebeed5ecbc9e88346f60c7a657965cf66f06b52`
- Test commit: `aebeed5ecbc9e88346f60c7a657965cf66f06b52`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 9.4 to 12.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 10 | 9.5 | 0 | 0 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/7b243176-f47e-480f-a30d-26eef3cd79bb) |
| 2 | pass | 100 | 12 | 12.1 | 1 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/bda41b6d-6b04-4f7a-829a-27292e27239c) |
| 3 | pass | 100 | 8 | 9.4 | 1 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/23434b3d-89bc-4de5-9aa5-0f652071d8ec) |

## What was observed on a clean machine

Attempt 2:

- 2 min: `Java runtime not installed in container environment`

Attempt 3:

- 1 min: `Java not found in container (no JDK installed)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
