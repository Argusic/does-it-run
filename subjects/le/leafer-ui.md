# leafer-ui

**Verdict: runs.** Argusic Score 97.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/leaferjs/leafer-ui, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/leafer-ui

## Pinned environment

- Project commit: `5b135b8a0c4f0045a71fd448a4357c21bc0ebcf2`
- Test commit: `5b135b8a0c4f0045a71fd448a4357c21bc0ebcf2`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 3; wall time 2.2 to 4.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 2 | 4.4 | 4 | 4 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/c351114c-43e6-4eed-b32d-9518a2cab55c) |
| 2 | pass | 100 | 0.14 | 3.3 | 0 | 0 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/f085b24f-4576-4d34-90bb-610c2582dc49) |
| 3 | pass | 100 | 0.37 | 2.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/133098cf-03c7-4afc-be63-6878d8c6538f) |

## What was observed on a clean machine

Attempt 1:

- 10 min: `Root package 'leafer-ui' (web variant) cannot run in Node.js: its dependencies @leafer-ui/web and @leafer/web-core are published as TypeScript source only (main: src/index.ts). Node.js cannot load .ts files without a transpiler.`
- 5 min: `First run of @leafer-ui/node failed: 'e.origin.createCanvas is not a function'. The node platform must be explicitly initialized by calling useCanvas() with a canvas backend (skia or napi) before creating Leafer instances.`
- 2 min: `skia-canvas v4.0.2 requires Node.js >= 20; container has Node.js v18.19.1. npm emitted EBADENGINE warning.`
- 10 min: `No test suite exists in the repository. No test runner configured, no test files found.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
