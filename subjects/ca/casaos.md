# CasaOS

**Verdict: runs with mocks.** Argusic Score 88.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/IceWhaleTech/CasaOS, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/casaos

## Pinned environment

- Project commit: `0d3b2f444ec0193193cf03eef6d43c6e35b0183e`
- Test commit: `0d3b2f444ec0193193cf03eef6d43c6e35b0183e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 3; wall time 7.1 to 12.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 87 | 15 | 12.7 | 8 | 6 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/ab1fd228-6143-4633-9f14-02a543bcabc9) |
| 2 | pass with mocks | 92 | 10 | 9.2 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/c20c7d32-bd82-4e3d-8e84-219a86f2cb8e) |
| 3 | pass with mocks | 87 | 10 | 7.1 | 12 | 9 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/a528b618-8feb-4291-b950-1dd4e414bc5f) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `No Go compiler in container`
- 1 min: `No yarn package manager`
- 1 min: `UI submodule not checked out`
- 1 min: `go build failed: missing codegen packages`
- 1 min: `URL files had trailing newlines causing panic`
- 2 min: `No gateway service for management address`
- `TestPorts fails (empty port list in container)`
- `UI private npm packages return 404`

Attempt 2:

- 2 min: `Go (Golang) compiler not installed in container`
- 2 min: `Codegen packages missing (codegen/casaos_api.go and codegen/message_bus/api.go)`
- 3 min: `Gateway and message-bus external services unreachable at startup`

Attempt 3:

- 1 min: `Go toolchain was absent: go: not found`
- 1 min: `go build failed because generated packages codegen and codegen/message_bus were missing`
- 1 min: `make build failed because the UI target referenced nonexistent CasaOS-UI`
- 1 min: `Default ./casa launch panicked opening /etc/casaos/casaos.conf: no such file or directory`
- 0.5 min: `Fixture setup failed because /bin/sh does not expand brace lists`
- 1 min: `The gateway mock was reaped between shell calls, causing connection refused`
- 2 min: `GET /v2/casaos/health/ports panicked with index out of range when Content-Type was absent`
- 2 min: `UI pnpm install failed with HTTP 404 for @icewhale/icewhale-files-openapi@1.3.0-alpha133`
- 0.5 min: `GET /v2/casaos/health/services returned 500 because dial unix /run/systemd/private failed`
- 0.5 min: `POST /v1/samba/connections returned 500 because no SMB server listened on port 445`
- 0.2 min: `sqlite3 CLI was not installed`
- 0.3 min: `Shell utilities were limited: time was missing and PIPESTATUS was unsupported by /bin/sh`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
