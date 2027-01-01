# kgateway

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/kgateway-dev/kgateway, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/kgateway

## Pinned environment

- Project commit: `f7c2e6e49f60c24b8c0039a21d7650a3304e3163`
- Test commit: `f7c2e6e49f60c24b8c0039a21d7650a3304e3163`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 3; wall time 14.6 to 87.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | timeout | none | n/a | 87.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/099bd449-d677-480f-a939-dff5910e0ced) |
| 2 | timeout | none | n/a | 87.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/244f8256-b5e0-42b2-a1ae-2d448869c19c) |
| 3 | pass | 100 | 13 | 14.6 | 3 | 3 | standard | reviewed on 2026-12-25 | [run](https://argusic.com/run/d481f001-d0ff-4728-9905-0a4fbdef8c66) |

## What was observed on a clean machine

Attempt 3:

- 2 min: `Go 1.26.x not installed on system; 'go' binary not found in PATH`
- `pkg/validator: TestDockerValidator_Validate 3 test cases fail: 'exec: docker: executable file not found in PATH'`
- `pkg/kgateway/translator/gateway: TestValidation/strict (28 subtests) and 2 TestBasic strict-mode subtests fail: docker not found`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
