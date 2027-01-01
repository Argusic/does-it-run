# openinframap

**Verdict: runs with mocks.** Argusic Score 56 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/openinframap/openinframap, licensed BSD-3-Clause, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/openinframap

## Pinned environment

- Project commit: `5f20a29a05946b5368598564615e92f6809ef5c4`
- Test commit: `5f20a29a05946b5368598564615e92f6809ef5c4`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, run with mocked services
- Valid runs: 2; wall time 6.7 to 10.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 10.4 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/305d7287-f6c8-477e-8984-7a1508e14814) |
| 2 | pass with mocks | 92 | 6 | 6.7 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/b234c0c6-2142-4c41-81e9-421e8e3a36ba) |

## What was observed on a clean machine

Attempt 2:

- 2 min: `Node.js 18 does not support import-with syntax used by sharp, Vite 7, and crypto.hash used by maplibre-gl`
- 1 min: `Backend requires DATABASE_URL env var and a running Postgres instance`
- `Chromium not installed; puppeteer frontend tests cannot run`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
