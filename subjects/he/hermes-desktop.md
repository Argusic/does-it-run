# hermes-desktop

**Verdict: runs.** Argusic Score 94.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/fathah/hermes-desktop, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/hermes-desktop

## Pinned environment

- Project commit: `2ed89070bc6c9e8231a37bb55df8a7722a3776b8`
- Test commit: `2ed89070bc6c9e8231a37bb55df8a7722a3776b8`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 3; wall time 13.5 to 19.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 25 | 19.6 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/07489770-ffb5-43a7-8d7f-9ed3e15aac85) |
| 2 | pass with mocks | 92 | 19 | 19.7 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/25a5fc6f-d4ec-4188-879e-991e88c7db33) |
| 3 | pass | 100 | 13 | 13.5 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/f7142231-4cc2-4609-93ae-c50328129ca5) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Node 18.19.1 is too old: @electron/get is ESM-only and fails with ERR_REQUIRE_ESM on postinstall`
- 5 min: `OPENROUTER_API_KEY in global process.env contaminates resolvedSecretMap() causing config-health test to falsely pass`
- 1 min: `Lint prettier warnings from edited test file`

Attempt 2:

- 5 min: `npm install failed: electron postinstall ERR_REQUIRE_ESM requiring @electron/get from electron/install.js on Node v18.19.1`
- 6 min: `vitest tests/config-health.test.ts failed: expected MODEL_KEY_MISSING issue to be defined but got undefined`
- 3 min: `Electron aborted: SUID sandbox helper not owned by root (no root in container)`
- 4 min: `npm run dev crashed with EMFILE: too many open files watching /work/repo/src/renderer`
- 3 min: `Remote connect failed with TypeError: fetch failed / ECONNREFUSED 127.0.0.1:19080 from main process`
- 4 min: `Remote connect opened an OAuth sign-in window loading /login and returned 404`

Attempt 3:

- 5 min: `localStorage is undefined in jsdom tests under Node.js 26 (vitest 4.x does not populate it as a global)`
- 3 min: `CI environment variable OPENROUTER_API_KEY leaked into resolvedSecretMap(), suppressing the MODEL_KEY_MISSING config-health check`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
