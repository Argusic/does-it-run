# js-reverse-mcp

**Verdict: runs.** Argusic Score 97.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/zhizhuodemao/js-reverse-mcp, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/js-reverse-mcp

## Pinned environment

- Project commit: `bf7dc506e8743ba1ec5bd3325c91818b9192e40e`
- Test commit: `bf7dc506e8743ba1ec5bd3325c91818b9192e40e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 3; wall time 2.9 to 3.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 6 | 3.9 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/9078e19e-661b-46da-96d4-cf337dc571dd) |
| 2 | pass | 100 | 2 | 2.9 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/30f7002c-a08d-4180-8eae-391458aa24a9) |
| 3 | pass | 100 | 12 | 3 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/e0995958-2375-4950-99be-7e6a2ac8dd7b) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Node.js v18.19.1 installed but project requires ^20.19.0 || ^22.12.0 || >=23`
- 1 min: `npm install without optionalDependencies leaves cloakbrowser missing; tsc fails on src/cloak.ts`
- 3 min: `No Google Chrome/chromium binary available on system; patchright install chrome needs root for apt deps`

Attempt 2:

- 1 min: `Node.js v18.19.1 installed but project requires v20.19+`

Attempt 3:

- 5 min: `Node.js v18.19.1 in container is below the project's required v20.19.0 minimum. npm install had engine warnings and yargs-parser (dependency) hard-blocks Node < 20.`
- 2 min: `TypeScript build failed at src/cloak.ts importing optional dependency 'cloakbrowser' which was not installed.`
- 2 min: `Test runner script used --test-force-exit (Node v20+) and --require with ESM (not supported in v18), and --no-warnings=ExperimentalWarning flag format was wrong.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
