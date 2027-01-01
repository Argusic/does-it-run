# open-codesign

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/OpenCoworkAI/open-codesign, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/open-codesign

## Pinned environment

- Project commit: `26c84984809b82f816eb9907a10eb706718f14af`
- Test commit: `26c84984809b82f816eb9907a10eb706718f14af`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 9.2 to 60 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 60 | 60 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/69931dcc-c720-4fd2-9af3-e3b1b766d6e6) |
| 2 | pass | 100 | 10 | 9.2 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/2d91c81b-8422-4221-bb05-253ee1e39b11) |
| 3 | pass | 100 | 25 | 24.9 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/f6d639ae-5b8f-4b95-a691-45a86a07092a) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `Node.js 18 installed but project requires 22+`
- 1 min: `pnpm not found`
- 3 min: `Build scripts blocked for esbuild, koffi, protobufjs, @google/genai, electron-winstaller`
- 3 min: `3 web-research tests failed: System Chrome not found`

Attempt 2:

- 2 min: `System Node.js is v18.19.1, project requires Node >=22. Downloaded and used node-v22.14.0 from nodejs.org.`
- 3 min: `pnpm v10 requires 'onlyBuiltDependencies' in package.json for esbuild, koffi, and protobufjs build scripts to run. Added '"onlyBuiltDependencies": ["electron", "esbuild", "koffi", "protobufjs"]' to pnpm config in package.json.`
- `3 tests fail because Chrome/Chromium is not installed on the system (need for research slides rendering).`

Attempt 3:

- 2 min: `Node.js 18 installed but project requires >=22`
- 1 min: `pnpm not available with fresh Node 22`
- 3 min: `3 test files (9 test suites) failed: System Chrome not found`
- 5 min: `45 tests failed: No usable sandbox (container environment)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
