# skrun

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/skrun-dev/skrun, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/skrun

## Pinned environment

- Project commit: `b1d963b36174c159cad07fe91cef0b3c7bbdb7d7`
- Test commit: `b1d963b36174c159cad07fe91cef0b3c7bbdb7d7`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 4 to 14.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.5 | 4 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/99c44cd8-ceb7-44b8-ad2f-514c37fc0738) |
| 2 | pass with mocks | 92 | 13 | 14.4 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/a6cabb8b-4b63-43ae-b278-065fa386ad06) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Node.js version 18.19.1 was installed, project requires >=22`

Attempt 2:

- 2 min: `System Node.js 18.19.1 does not meet project requirement >=22`
- 1 min: `pnpm not installed`
- 3 min: `zlib.createZstdDecompress is not a function in Node.js 22 (missing zstd support)`
- 2 min: `Test RT-9 failed because .env set SKRUN_ALLOW_SERVER_KEY_CUSTOM_BASE_URL=true affecting runtime test expectations`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
