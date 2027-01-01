# agent-dispatch

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Audrey-cn/agent-dispatch, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/agent-dispatch

## Pinned environment

- Project commit: `a97c4c487a825d16ee88d6b101ac2d7ca639fa68`
- Test commit: `a97c4c487a825d16ee88d6b101ac2d7ca639fa68`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 9.4 to 23.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 9 | 9.4 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/8964ba89-eb29-484e-80a6-932878bab9e2) |
| 2 | pass with mocks | 92 | 5 | 23.1 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/117ba61a-f922-41fd-a7b0-3b10c0a1d374) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Node.js 18 is installed system-wide but project requires 22.13+; downloaded and used Node 22.14 prebuilt binary`
- 3 min: `7 tests failed due to group-writable directories created by mkdirSync under umask 0002 , security checks in trustedExecutable and upgrade trusted() require non-group-writable dirs`

Attempt 2:

- 2 min: `Node.js v18.19.1 too old (requires ^22.13.0)`
- 5 min: `Container umask 0002 creates group-writable dirs; security checks in owned() reject them`
- 2 min: `Electron SUID sandbox helper not configured (no root in container)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
