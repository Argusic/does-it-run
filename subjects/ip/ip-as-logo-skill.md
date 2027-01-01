# ip-as-logo-skill

**Verdict: runs.** Argusic Score 73.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/s1dashu/ip-as-logo-skill, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/ip-as-logo-skill

## Pinned environment

- Project commit: `1799de747f2b4e8b66cf8d9ac1055c7b7f79c2b7`
- Test commit: `1799de747f2b4e8b66cf8d9ac1055c7b7f79c2b7`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 0.7 to 1.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.5 | 1.4 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/1a0a7b24-3d2d-460d-ab40-c36824ead52e) |
| 2 | fail | 20 | 0 | 0.7 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/a13ee11d-e7c1-4f43-86ec-b7815a4d14e1) |
| 3 | pass | 100 | 5 | 1.5 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/74a6664a-d9c9-49d3-988f-e16f2102b494) |

## What was observed on a clean machine

Attempt 1:

- 0.5 min: `npx skills CLI requires Node.js >= 22.20.0; system has v18.19.1`

Attempt 2:

- `npx skills CLI requires Node.js >=22.20.0 but container has v18.19.1`

Attempt 3:

- 2 min: `npx skills@latest install requires Node.js >=22.20.0 but container has v18.19.1; latest CLI fails with SyntaxError for node:zlib.crc32`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
