# bundlewatch

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/bundlewatch/bundlewatch, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/bundlewatch

## Pinned environment

- Project commit: `95997ac3bdf7ff1e3ec75bf123a2b06051e39b7d`
- Test commit: `95997ac3bdf7ff1e3ec75bf123a2b06051e39b7d`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 1.7 to 2.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.25 | 2.1 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/d910f7dd-e0c0-47ce-9dd7-1086d56538d6) |
| 2 | pass | 100 | 0.6 | 1.7 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/c9d58db1-6a78-4b7f-9f11-f77ea6e58577) |

## What was observed on a clean machine

Attempt 1:

- 0.5 min: `Snapshot mismatch: gzip size differed by environment (248.46KB vs 248.5KB)`
- 0.1 min: `yarn not available, Makefile targets expect it`

Attempt 2:

- 0.4 min: `Stale snapshots: actual file sizes differed from committed snapshot values (248.79KB→248.5KB, 254427→254466 bytes, etc.)`
- 0.2 min: `yarn not available; Makefile uses yarn but npm install works fine`
- 0.1 min: `check-versions.sh compares node version (v18.19.1) against .nvmrc (v20.15.1); will exit 1 in non-CI mode`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
