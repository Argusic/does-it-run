# postman-chinese-injector

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/hlmd/postman-chinese-injector, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/postman-chinese-injector

## Pinned environment

- Project commit: `4e3a1bbf66995d6fbe8917a4809df9b3ccf02f2f`
- Test commit: `4e3a1bbf66995d6fbe8917a4809df9b3ccf02f2f`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 2; wall time 1.8 to 4.3 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 2 | 1.8 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/b4bdd608-39c1-4495-881e-c88d03ea601e) |
| 2 | pass with mocks | 92 | 3 | 4.3 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/e153d80b-a399-4b91-9ba1-833bd7cda13f) |

## What was observed on a clean machine

Attempt 1:

- `Node v18.19.1 is below the required >=22.12 , @electron/asar@4 engines warn but still install and work`

Attempt 2:

- 2 min: `@electron/asar@4 is ESM-only and requires Node >=22.12; Node v18.19.1 is in this container, causing SyntaxError at import and ERR_REQUIRE_ESM at require()`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
