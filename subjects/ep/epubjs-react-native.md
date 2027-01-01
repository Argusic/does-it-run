# epubjs-react-native

**Verdict: runs with mocks.** Argusic Score 92 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/victorsoares96/epubjs-react-native, licensed MIT, written in TypeScript.

Evidence and recordings: https://argusic.com/subject/epubjs-react-native

## Pinned environment

- Project commit: `c2a32f8916485b678407437042aeab091b31e340`
- Test commit: `c2a32f8916485b678407437042aeab091b31e340`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 2; wall time 4.7 to 7.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 0.5 | 7.2 | 2 | 2 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/96e00135-1b9c-4d5b-bdd5-9d6bf433caa8) |
| 2 | pass with mocks | 92 | 1.5 | 4.7 | 3 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/fac52721-f286-40f9-8e8a-d8ddcd530347) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Missing mock file src/mocks/react-native-webview (file referenced in jest.setup.ts but did not exist)`
- 3 min: `Existing test was it.todo placeholder , no real test coverage`

Attempt 2:

- 5 min: `Missing react-native-webview mock: jest.setup.ts required ./src/mocks/react-native-webview but it didn't exist`
- 3 min: `@babel/plugin-transform-private-methods not configured: react-native 0.75 uses private class fields which Jest/babel couldn't parse`
- 10 min: `No meaningful tests existed: only it.todo('write a test')`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
