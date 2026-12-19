# gateway

**Verdict: runs.** Argusic Score 73.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Portkey-AI/gateway, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/run/f0da9163-d88c-4c55-a093-60c5c9ab9036

## Pinned environment

- Project commit: `669825cbe89ee51569918b8f78a9db486fd69dd4`
- Test commit: `669825cbe89ee51569918b8f78a9db486fd69dd4`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 3; wall time 14.6 to 30.2 minutes
- Methodology: version 1.6, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 22 | 30.2 | 7 | 7 | standard | not yet reviewed | [run](https://argusic.com/run/f0da9163-d88c-4c55-a093-60c5c9ab9036) |
| 2 | fail | 20 | n/a | 14.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/ad8d8ff5-b2eb-4be2-8b40-8cbb7ee38fd8) |
| 3 | pass | 100 | 40 | 18.1 | 11 | 11 | standard | not yet reviewed | [run](https://argusic.com/run/683fe11d-03c3-408b-afa7-c41cef58f91f) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `jest.mock() paths in 4 test files pointed into tests/ instead of src/`
- 5 min: `ResponseService constructor signature drift: test passed 4 args but source expects 2 (RequestContext, HooksService)`
- 2 min: `PreRequestValidatorService.getResponse() return type changed; tests accessed .status on wrapper object`
- 3 min: `ProviderContext.getHeaders/getBaseURL mock expectations mismatched source API`
- 5 min: `Top-level await in src/utils/env.ts incompatible with ts-jest CommonJS transform`
- 1 min: `TypeScript error: 'version' missing from Params interface (src/types/requestBody.ts)`
- 1 min: `TypeScript error: 'default' property on union type ParameterConfig | ParameterConfig[] (src/providers/open-ai-base/index.ts)`

Attempt 3:

- 5 min: `jest.mock() relative paths in 4 test files resolved to tests/unit/src/ instead of src/`
- 3 min: `ResponseService constructor expected 4 args but actual takes 2 (RequestContext, HooksService)`
- 4 min: `responseHandler() call signature mismatch: test expected 10 args in wrong order, actual has 12`
- 4 min: `PreRequestValidatorService.getResponse() returns {response, modelPricingConfig} but test treated result as raw Response`
- 2 min: `bytez/api.ts: Property 'version' does not exist on type 'Params'`
- 2 min: `open-ai-base/index.ts: Property 'default' does not exist on union type ParameterConfig | ParameterConfig[]`
- 1 min: `requestContext.test.ts: mock call count accumulated across tests causing false failure`
- 5 min: `src/utils/env.ts: Top-level await not supported by ts-jest CommonJS output`
- 2 min: `Integration tests (src/tests/, tests/integration/) require API credentials and running server`
- 1 min: `tests/integration/src/handlers/.creds.json missing causing suite load failure`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
