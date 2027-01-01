# headscale

**Verdict: runs.** Argusic Score 90.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/juanfont/headscale, licensed BSD-3-Clause, written in Go.

Evidence and recordings: https://argusic.com/subject/headscale

## Pinned environment

- Project commit: `f227d68781a1777c41f16036f4260b27f01ab014`
- Test commit: `f227d68781a1777c41f16036f4260b27f01ab014`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 3; wall time 32.4 to 83.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 72 | 1.5 | 83.2 | 3 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/6ebb1eee-4b5b-4679-8977-9177726efd7a) |
| 2 | pass | 100 | 18 | 47 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/ced79dae-ef84-48df-9bf2-849d333659ff) |
| 3 | pass | 100 | 5 | 32.4 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/14bd55a4-aa2d-402e-81b9-b3f88cb5a8ff) |

## What was observed on a clean machine

Attempt 1:

- `tscli binary not found in PATH`
- `tofu binary not found in PATH`
- `No Docker daemon available`

Attempt 2:

- 1 min: `Go 1.27.0 not found in PATH`
- `tofu and tscli binaries required for some servertest tests (TestAPIv2OAuthScopes, TestAPIv2/TSCLI, TestAPIv2/Terraform)`
- `Docker not available; integration tests (cmd/hi, integration/) cannot run`

Attempt 3:

- `hscontrol/servertest tests require external binaries (tofu, tscli) not available in this environment`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
