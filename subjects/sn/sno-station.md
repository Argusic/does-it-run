# sno-station

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/sno-ai/sno-station, licensed Apache-2.0, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/sno-station

## Pinned environment

- Project commit: `bbb01afeb56ac6058b426c56640885028979aae3`
- Test commit: `bbb01afeb56ac6058b426c56640885028979aae3`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 12.1 to 15.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 28 | 15.1 | 6 | 6 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/98441262-1814-4b76-b289-5385f7023247) |
| 2 | pass | 100 | 11 | 12.1 | 7 | 7 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/d57a3dc5-9517-45d0-b52d-d00a2fe4aac0) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `System Node.js v18.19.1 is too old (requires >=24.15.0)`
- 3 min: `openclaw preinstall script hard-blocks Node <22.22.3`
- 2 min: `onnxruntime-node install script fails with 404 on CUDA binary download`
- 2 min: `tsdown (rolldown/code bundler) requires Node 22+`
- 1 min: `vitest 4.x requires Node 22+`
- 5 min: `10 mem-claw unit test files fail (26/90 tests) with sidecar-unreachable and crypto init errors`

Attempt 2:

- 0.3 min: `Node v18.19.1 pre-installed but project requires >=24.15.0`
- 0.5 min: `onnxruntime-node@1.21.1 postinstall tried to download GPU binary (got 404) because nvcc not found`
- 0.5 min: `unzip command not found, needed by sno-station-mem postinstall script to extract simple-tokenizer`
- 0.3 min: `npm allow-scripts blocked install scripts for 14 packages (esbuild, onnxruntime, etc.)`
- `openclaw package installed but dist/plugin-sdk/ subdirectory is missing; openclaw/plugin-sdk/* module resolution fails`
- 0.2 min: `MissingDekError: crypto DEK not provisioned, causing some mem-claw tests to fail`
- `typecheck fails on mem-claw with 48 TS errors due to missing openclaw/plugin-sdk/* module types`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
