# paths-filter

**Verdict: runs.** Argusic Score 93.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/dorny/paths-filter, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/paths-filter

## Pinned environment

- Project commit: `ceb8a2b8f2d89434be7ff52d3de7ec3738c5cc9d`
- Test commit: `ceb8a2b8f2d89434be7ff52d3de7ec3738c5cc9d`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 1.6 to 29.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 1.7 | 3.3 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/a6c3af86-277f-4fa8-a14f-82782a0a112c) |
| 2 | pass | 80 | 3 | 29.8 | 1 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/2fd4f737-e3ce-4765-a88f-e9352937bf7e) |
| 3 | pass | 100 | 2 | 1.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/b3d20281-808f-4593-8233-8a22cdcb18af) |

## What was observed on a clean machine

Attempt 1:

- `npm EBADENGINE warning: package requires node >= 24 but container has v18.19.1`

Attempt 2:

- 1 min: `npm EBADENGINE warning: engine node>=24 required, but v18.19.1 available`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
