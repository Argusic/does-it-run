# NginxProxyGuard

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/svrforum/NginxProxyGuard, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/nginxproxyguard

## Pinned environment

- Project commit: `b7771f04989d2413e1e07886e7b9a240c2237885`
- Test commit: `b7771f04989d2413e1e07886e7b9a240c2237885`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 1; wall time 5.5 to 5.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 12 | 5.5 | 3 | 3 | standard | reviewed on 2026-12-31 | [run](https://argusic.com/run/26454d0e-0d84-487c-9bf0-d7cd7a768d33) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Go not installed in container (apt only has 1.22, project needs 1.26+)`
- 1 min: `Node.js 18 too old for UI build (missing node:util.styleText)`
- `Integration tests fail without Docker stack`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
