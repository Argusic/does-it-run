# MsEdgeTTS

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Migushthe2nd/MsEdgeTTS, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/msedgetts

## Pinned environment

- Project commit: `40a59155a6977192fb71a473e6bd97dad97798ec`
- Test commit: `40a59155a6977192fb71a473e6bd97dad97798ec`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 3 to 26 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 0.1 | 26 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/494eb656-6745-4516-aaf9-5cfef8a5dcd3) |
| 2 | pass with mocks | 92 | 1 | 3 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/1456feda-bb8e-4e81-a9bd-94a5bf40e57f) |

## What was observed on a clean machine

Attempt 1:

- 0.4 min: `pnpm not pre-installed; installed via npm to ~/.local/bin`
- 5 min: `Jest sandbox strips globalThis.crypto in Node 18 , ReferenceError on crypto.subtle.digest and crypto.getRandomValues`
- 8 min: `Tests connecting to real Microsoft Edge TTS API get HTTP 403 , no network access to the endpoint`
- 3 min: `Metadata stream not closed on turn.end causing toFile to hang for metadata test`

Attempt 2:

- 2 min: `ReferenceError: crypto is not defined in Node 18 Jest test environment`
- 5 min: `Microsoft Edge Read Aloud WebSocket endpoint returns 403 from this environment (5 integration tests fail)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
