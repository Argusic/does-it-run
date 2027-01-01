# excaliself

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/maciekzygmunt/excaliself, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/excaliself

## Pinned environment

- Project commit: `e2d9506c540fc45a774317a6476cd023ee224727`
- Test commit: `e2d9506c540fc45a774317a6476cd023ee224727`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 4.9 to 8.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 3 | 4.9 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/f475491d-30b1-4ea3-9f6e-efff1bcc842e) |
| 2 | pass | 100 | 8.5 | 8.9 | 0 | 0 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/6b979b0e-d560-4d7f-9571-6eb4404a8666) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Node 18 too old: startup error 'node:util' missing 'styleText' export in rolldown`
- 1 min: `rolldown native binding missing after initial install under Node 18`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
