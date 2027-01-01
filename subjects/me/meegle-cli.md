# meegle-cli

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/larksuite/meegle-cli, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/meegle-cli

## Pinned environment

- Project commit: `fa10b201eab44f56cc6d8e9f2e35ef0657de4320`
- Test commit: `fa10b201eab44f56cc6d8e9f2e35ef0657de4320`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 3.9 to 13.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 6 | 3.9 | 0 | 0 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/39a66821-6745-46cb-ab32-786cd28aeb61) |
| 2 | pass with mocks | 92 | 0.8 | 13.4 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/61c712b8-b76f-4221-b32c-41c80bbf01d6) |

## What was observed on a clean machine

Attempt 2:

- 1 min: `Go compiler not found in container; cannot build from source`
- 3 min: `SSL_CERT_FILE ignored by Go's TLS stack for self-signed cert without SANs`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
