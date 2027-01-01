# codex-router

**Verdict: runs.** Argusic Score 46.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/duolahypercho/codex-router, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/codex-router

## Pinned environment

- Project commit: `0a70b48c0ed7039034d097b4fd6a0e7e1e969143`
- Test commit: `0a70b48c0ed7039034d097b4fd6a0e7e1e969143`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 3; wall time 12 to 29.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 29.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/41c47dfb-b95f-4c1f-916f-22527e89099e) |
| 2 | fail | 20 | n/a | 12 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/8372644a-fe5d-41d1-92cc-adf68ac87160) |
| 3 | pass | 100 | 43 | 22.4 | 3 | 3 | standard | reviewed on 2026-12-28 | [run](https://argusic.com/run/121e30fc-6e0b-468e-9506-dc8b9f5e489c) |

## What was observed on a clean machine

Attempt 3:

- 3 min: `Node.js v18 required >=22.19; downloaded v22.19.0 binary`
- 2 min: `systemd user service not available in container; systemctl --user daemon-reload failed`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
