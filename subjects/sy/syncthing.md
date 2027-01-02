# syncthing

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/syncthing/syncthing, licensed MPL-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/syncthing

## Pinned environment

- Project commit: `522e0171184e370dd85feebee9b58508930052be`
- Test commit: `522e0171184e370dd85feebee9b58508930052be`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 17.4 to 17.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 20 | 17.4 | 2 | 2 | standard | reviewed on 2027-01-01 | [run](https://argusic.com/run/7e0fd16b-e5c3-4d8e-a6b0-e5bc3fcb9b91) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Go compiler not found in environment`
- 1 min: `Build produced version string '522e0171' which fails validation regex (no git tags found)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
