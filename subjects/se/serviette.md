# serviette

**Verdict: runs with mocks.** Argusic Score 71.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/pathwaycom/serviette, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/serviette

## Pinned environment

- Project commit: `fc9fa33a54f036a1d3529fa75315c1bcf57d23cb`
- Test commit: `fc9fa33a54f036a1d3529fa75315c1bcf57d23cb`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services
- Valid runs: 3; wall time 14.2 to 86 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 1.2 | 86 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/13ecb31e-bc7a-4de0-a080-6169b0fd5d78) |
| 2 | fail | 30 | 2.5 | 41.3 | 1 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/e54b6368-2306-4a48-bfa9-9e9b14e9314b) |
| 3 | pass with mocks | 92 | 8 | 14.2 | 1 | 1 | standard | reviewed on 2026-12-25 | [run](https://argusic.com/run/7c87fdce-b490-4502-ab9c-309b5adc540e) |

## What was observed on a clean machine

Attempt 1:

- 55 min: `Pathway native Rust engine cryptographically validates license key (no demo key available without sign-in at pathway.com)`
- 5 min: `DuckDB subscribe-based mock initially stored all values as strings, causing ConversionException for numpy array embedding columns`

Attempt 2:

- 20 min: `Pathway requires a free license key from https://pathway.com/framework/get-license but the sign-up requires interactive GitHub/LinkedIn OAuth that cannot be automated in a headless container. The Pathway Rust engine binary (engine.abi3.so)`

Attempt 3:

- 15 min: `Pathway license key required for DuckDB connector (compiled Rust entitlement check, cannot be mocked). The 18 slow/e2e tests and all integration tests skip when PATHWAY_LICENSE_KEY is unset , consistent with the project's own CI design.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
