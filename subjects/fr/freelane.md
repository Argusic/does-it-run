# freelane

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/trefeon/freelane, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/freelane

## Pinned environment

- Project commit: `b60bf7cfbe25c5824fb7490492844a50ea89cf5f`
- Test commit: `b60bf7cfbe25c5824fb7490492844a50ea89cf5f`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 3.2 to 5.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 8.5 | 5.2 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/fbe07cc5-b89f-47c1-93f6-b6a6634a757a) |
| 2 | pass | 100 | 5.2 | 3.2 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/5d98b17e-dbb0-459f-a64c-305d8a75134b) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Go 1.26.9 not installed in container`
- 2 min: `Node.js v18.19.1 too old , Vite 8 requires ^20.19.0 || >=22.12.0`

Attempt 2:

- 2.5 min: `Go compiler not pre-installed in container`
- `Frontend vite build fails on Node 18 (requires Node ≥20)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
