# mainplane

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/mainplane-ai/mainplane, licensed MIT, written in Go.

Evidence and recordings: https://argusic.com/subject/mainplane

## Pinned environment

- Project commit: `e7a7d36222cb41e6023ef525eec2b959a285eaa6`
- Test commit: `e7a7d36222cb41e6023ef525eec2b959a285eaa6`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 5.4 to 15.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 5.3 | 5.4 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/2cf5ab24-6cc5-437a-b824-9b0a7f176553) |
| 2 | pass | 100 | 12 | 15.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/439a8728-192b-4482-bfdf-27b5ce541e8c) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Cloudflare quick tunnel rate limited (429) - tunnel not available`
- `Web UI not embedded in binary (prebuilt binary, not built from source with go generate)`
- 1 min: `DERP relay connection fails with url:https://localhost - mesh tries wss://localhost:443 which doesn't exist`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
