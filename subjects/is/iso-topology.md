# iso-topology

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/NexusFox88/iso-topology, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/iso-topology

## Pinned environment

- Project commit: `4b59af67b662f10b65537b50bbc367bf896d571b`
- Test commit: `4b59af67b662f10b65537b50bbc367bf896d571b`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 7.4 to 9.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 9.4 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/2d8296c4-b320-42f3-be8d-c51708152364) |
| 2 | pass | 100 | 2 | 7.4 | 0 | 0 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/44f84d49-8730-4384-b273-f536446ca523) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Go 1.25.0 not installed in container`
- 0.5 min: `npm global install fails (EACCES, no root)`
- `Node.js v18.19.1 is below the >=20 requirement`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
