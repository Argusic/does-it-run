# agent-governance-toolkit

**Verdict: runs.** Argusic Score 97.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/microsoft/agent-governance-toolkit, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/agent-governance-toolkit

## Pinned environment

- Project commit: `6b644564d112b879e48183bc1655fcf73c86d23e`
- Test commit: `6b644564d112b879e48183bc1655fcf73c86d23e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 3; wall time 13.5 to 44.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 17 | 18 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/2289a46a-18f2-4303-98b0-22847423f997) |
| 2 | pass with mocks | 92 | 42 | 44.9 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/43dcb03a-39cd-4924-9a5b-4e8c4bc668cd) |
| 3 | pass | 100 | 13 | 13.5 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/7483e99c-ed34-489d-abe3-0647cd0682c3) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Externally-managed Python environment prevents system-wide pip installs`
- 7 min: `agent-control-specification <0.5.0,>=0.4.0b0 not on PyPI`
- 1 min: `OPA binary not found (required by policy engine)`
- 1 min: `SubprocessSandboxProvider tests fail because 'python' executable not found (only python3 exists)`

Attempt 2:

- 35 min: `agent-control-specification 0.4.0b0 requires Rust build; PyPI only has 0.3.1b1 without bundled OPA`
- 3 min: `Rego policies use OPA v0 syntax (without default keyword) causing eval conflicts with OPA v1.2`
- 2 min: `Smoke test references SLO on agent_sre module but agent-sre is a deprecation stub; SLO lives in agent_sre.slo submodule`
- 1 min: `policy_test.replay used run_sync from ACS 0.4.x but only 0.3.x was available; also missing is_allowed on InterventionPointResult`
- 0.5 min: `Test expectations for warn verdict changed in ACS 0.4.x (warn becomes allow with warning attached)`
- 0.5 min: `agent-did prefix changed from did:agentmesh: to did:mesh:`

Attempt 3:

- 5 min: `Missing agent-control-specification dependency (needs local build from policy-engine/sdk/python)`
- 0.5 min: `test_subprocess_echo test used 'python' not 'python3'`
- 2 min: `OPA binary not found for Rego policy evaluation`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
