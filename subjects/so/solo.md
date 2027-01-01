# solo

**Verdict: runs.** Argusic Score 92.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/solo-agent/solo, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/solo

## Pinned environment

- Project commit: `9d58e66769ed2479c089b531705f09223d37fff3`
- Test commit: `9d58e66769ed2479c089b531705f09223d37fff3`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 16.5 to 55.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 93.33 | 55 | 55.9 | 6 | 4 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/9d0e0a84-488e-4a07-81f2-e83321f9e85a) |
| 2 | pass with mocks | 92 | 15 | 16.5 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/6fed45eb-c563-492b-b124-6c60e7230c2f) |

## What was observed on a clean machine

Attempt 1:

- 8 min: `Go toolchain and Node 20+ missing from image`
- 15 min: `No Docker/container runtime, but project scripts require docker for PostgreSQL`
- 12 min: `PostgreSQL 16 (jammy build) missing jammy runtime libs libicu70/libldap-2.5-0/libpq5/libreadline8/libtirpc3t64`
- 8 min: `Missing lsof broke make stop/rebuild ('refusing to stop ... not owned by this checkout')`
- 10 min: `message-sharing (headless clipboard), user-avatar (photo upload), channel-split (layout) specs hang in headless Chromium in this container`

Attempt 2:

- 2 min: `Go 1.25+ not installed`
- 2 min: `Node.js 18.19 (needs 20+)`
- 3 min: `PostgreSQL not installed, Docker not available`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
