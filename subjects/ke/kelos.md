# kelos

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/kelos-dev/kelos, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/kelos

## Pinned environment

- Project commit: `2ba9bb60f9fa4427d5bde9861d4afc4b7101dfa8`
- Test commit: `2ba9bb60f9fa4427d5bde9861d4afc4b7101dfa8`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 10.7 to 19.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 9.8 | 10.7 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/9de2fa2d-773b-4dc6-83f8-6d64174d4400) |
| 2 | pass | 100 | 12.5 | 19.6 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/480f4a9b-a731-4e96-b41e-0fe5e64cfc0a) |

## What was observed on a clean machine

Attempt 2:

- 3 min: `Go 1.27.4 (latest) missing stdlib packages (crypto/ed25519, hash/adler32, etc.) required by dependency shim code targeting go 1.25`
- 1 min: `GOPROXY was empty in environment, preventing module downloads`
- 1 min: `GOPATH/GOROOT collision on first Go install attempt`
- `Integration test (test/integration/install) timed out at 300s , needs a running Kubernetes envtest cluster with conversion webhook setup`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
