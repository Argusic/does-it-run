# Sloth

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Clivern/Sloth, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/run/f3cf339e-e331-4029-85f2-4ead23ae391a

## Pinned environment

- Project commit: `34e244661c51f65bfad9433f6ab8824b0e4242b8`
- Test commit: `34e244661c51f65bfad9433f6ab8824b0e4242b8`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 9.1 to 9.1 minutes
- Methodology: version 1.4, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Run page |
|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 9 | 9.1 | 4 | 4 | [run](https://argusic.com/run/f3cf339e-e331-4029-85f2-4ead23ae391a) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Go 1.27.4 not found in PATH`
- 4 min: `PostgreSQL not installed`
- 1 min: `NATS not installed`
- 1 min: `PostgreSQL role 'postgres' did not exist`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
