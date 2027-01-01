# httprunner

**Verdict: runs.** Argusic Score 46.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/httprunner/httprunner, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/httprunner

## Pinned environment

- Project commit: `47996ed22fb19dd911e382002cceb898a2897f06`
- Test commit: `47996ed22fb19dd911e382002cceb898a2897f06`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 3; wall time 14 to 86.5 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 34 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/5acebd3a-2666-41f3-a416-4d31c810945b) |
| 2 | fail | 20 | n/a | 86.5 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/ec22056f-b1fc-43c5-ad14-289f97a71ba6) |
| 3 | pass | 100 | 14 | 14 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/ee0acfa5-afa6-4341-b7f0-111473fbde7a) |

## What was observed on a clean machine

Attempt 3:

- 2 min: `Go 1.23.7 not installed in container`
- 3 min: `Nested go.mod in internal/scaffold/templates/plugin/ prevents //go:embed from root module`
- 4 min: `nil pointer dereference in responseObject.Validate when running hrp run from CLI (not go test)`
- 1 min: `TestCallMCPTool hangs connecting to external MCP servers (uv, npx) not installed`
- 1 min: `Server test (TestInvokeToolHandler) fails due to missing MCP config file`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
