# supergateway

**Verdict: runs with mocks.** Argusic Score 56 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/supercorp-ai/supergateway, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/supergateway

## Pinned environment

- Project commit: `fee666154a103998cfa19ec90c136e014b0544c2`
- Test commit: `fee666154a103998cfa19ec90c136e014b0544c2`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, no run possible
- Valid runs: 2; wall time 70.1 to 78.3 minutes
- Methodology: version 1.6, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 0.5 | 78.3 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/ca5ec4ad-2de4-496a-9e19-7f8e9fe46521) |
| 2 | fail | 20 | n/a | 70.1 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/e1a7dc00-5d70-4df4-a237-5e70c8baffab) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `TypeScript type errors in tests/api.test.ts when using ts-node without transpileOnly: 'autoApprove' missing from SupergatewayServerConfig, 'outputTransport' missing 'stdio' in SupergatewayEndpointConfig, string literal widening on config ob`
- `tests/oauthCallback.test.ts: 'a free port taken on ::1...' flaky test failure (assert.strictEqual(1, 2)) , the mock creates server.listen that emits 'error' via process.nextTick, and the test expects 2 listening servers after the mock refus`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
