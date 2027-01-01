# codex-proxy-rs

**Verdict: runs.** Argusic Score 60 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/zyycn/codex-proxy-rs, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/codex-proxy-rs

## Pinned environment

- Project commit: `c54a1e2e5d803322d24a609a605436b1dcfbf143`
- Test commit: `c54a1e2e5d803322d24a609a605436b1dcfbf143`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 2; wall time 13 to 25.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 25.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/cff57ab4-95b1-425f-a8d7-f8a86958fcc0) |
| 2 | pass | 100 | 12 | 13 | 5 | 5 | standard | reviewed on 2026-12-25 | [run](https://argusic.com/run/dd7026dd-cee6-4875-a211-7c185f8de2e1) |

## What was observed on a clean machine

Attempt 2:

- 2 min: `No Rust toolchain installed`
- 1 min: `Node.js v18 too old for frontend (requires >=24)`
- 5 min: `PostgreSQL and Redis not available as services`
- 1 min: `PostgreSQL unix socket directory /var/run/postgresql not writable`
- 1 min: `Redis password not set but config required one`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
