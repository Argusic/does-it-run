# pi-agent-browser-native

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/fitchmultz/pi-agent-browser-native, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/pi-agent-browser-native

## Pinned environment

- Project commit: `6d4f6fefa14cf00fd0bb72cc50cace295aa55871`
- Test commit: `6d4f6fefa14cf00fd0bb72cc50cace295aa55871`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 38.5 to 84.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 3.5 | 84.2 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/bc12e461-044c-4701-acd4-2b7b7d1ae4cc) |
| 2 | pass with mocks | 92 | 3 | 38.5 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/f1b85f29-18c4-480c-b9ff-d44c8240e543) |

## What was observed on a clean machine

Attempt 1:

- 20 min: `Container umask 0002 creates group-writable directories (0o775) rejected by isTrustedPosixDirectory in managed-session-storage.ts`

Attempt 2:

- 2 min: `Node 18.19.1 is below the required 24.21.0`
- 1 min: `Container umask 0002 caused 4 tests in process.test.ts to fail , isTrustedPosixDirectory rejects group-writable .git dirs created by git init`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
