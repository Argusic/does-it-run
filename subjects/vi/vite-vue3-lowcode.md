# vite-vue3-lowcode

**Verdict: runs.** Argusic Score 90.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/buqiyuan/vite-vue3-lowcode, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/vite-vue3-lowcode

## Pinned environment

- Project commit: `c83cfceb781c596a84bc3e794ec706d8983dce89`
- Test commit: `c83cfceb781c596a84bc3e794ec706d8983dce89`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services, no run possible
- Valid runs: 3; wall time 5.6 to 7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 4 | 5.6 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/667a6caf-6684-491a-95c7-943ae1915c2a) |
| 2 | pass with mocks | 92 | 8.5 | 7 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/19681f8a-5743-4fb4-bcbf-2942597cc5da) |
| 3 | fail | 80 | 2.5 | 7 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/e46dff86-1a6f-4864-bfc5-40b9311650f7) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Malformed 'packageManager' field in package.json ("^pnpm@6.32.4") causing ERR_PNPM_OTHER_PM_EXPECTED`
- 1 min: `pnpm not available in container - only npm was installed`
- 0.5 min: `pnpm 12.x blocked build scripts for core-js, esbuild, vue-demi (ERR_PNPM_IGNORED_BUILDS)`
- 0.5 min: `pinia 2.3.1 uses hasInjectionContext from Vue 3.3+ but project has Vue 3.2.37, causing build failure`
- 1 min: `Production build ran out of memory with default 4096 MB heap due to monaco-editor`

Attempt 2:

- 1 min: `pnpm not installed/not in PATH (npm reported pnpm existed but shell could not find it)`
- 2.5 min: `Peer dependency conflict: npm resolved pinia to 2.3.1 which requires vue ^3.5.11, but project uses vue@3.2.37`
- 0.5 min: `Build OOM with default Node.js heap (monaco-editor is large)`
- `hasInjectionContext not exported by vue-demi (caused by mismatched pinia version)`

Attempt 3:

- 1 min: `pinia 2.3.1 requires hasInjectionContext from vue-demi, not present in vue-demi 0.14.10`
- 1 min: `vite build OOM with default Node.js heap (JS heap out of memory)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
