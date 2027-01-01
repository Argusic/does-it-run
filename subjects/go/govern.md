# govern

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/decionis/govern, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/govern

## Pinned environment

- Project commit: `805cecec83ff76f38be56d14e9333d3e00089591`
- Test commit: `805cecec83ff76f38be56d14e9333d3e00089591`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 1 to 1.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 1 | 1.4 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/85f10212-a593-4629-a344-678d9d83b204) |
| 2 | pass | 100 | 0.5 | 1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/0420404f-6a9b-43f3-91d5-a407716ec26d) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `'npm test' in azure-devops/tasks/govern failed because Node 18's 'node --test' does not expand globs, and the double-quoted glob pattern "dist/test/*.test.js" was passed literally to node instead of being expanded by sh`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
