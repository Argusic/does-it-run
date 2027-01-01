# ibm-opensource/AssetOpsBench

**Verdict: runs with mocks.** Argusic Score 56 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/ibm-opensource/AssetOpsBench, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/ibm-opensource-assetopsbench

## Pinned environment

- Project commit: `7f1c092f533c23bab6dc60cfefc2681ae70534cd`
- Test commit: `7f1c092f533c23bab6dc60cfefc2681ae70534cd`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, no run possible
- Valid runs: 2; wall time 4.9 to 21.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 2 | 21.8 | 8 | 8 | standard | not yet reviewed | [run](https://argusic.com/run/13e7b306-68f0-487d-8b8a-5825dfdd7f51) |
| 2 | fail | 20 | n/a | 4.9 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/1409919d-17b0-40a9-9c40-d1e02485fc4f) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `uv package manager not installed`
- 2 min: `uv sync: 271 packages installed`
- 8 min: `Resolver _import_target rejected test fake class (servers.tsfm.tests...) because prefix not in {sktime,sklearn,pyod}`
- 14 min: `evaluate_static_json missing evaluation_metadata parameter and car_score feature`
- 1 min: `observability/file_exporter.py: No module named google.protobuf`
- 1 min: `observability/file_exporter.py: No module named opentelemetry.exporter`
- 1 min: `test_tsfm_resolver_security: No module named pyod`
- 5 min: `model_store _has_param/_require_model_path_param used relative import that failed in MCP tool context`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
