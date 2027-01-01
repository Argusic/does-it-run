# ibm-foundation/AssetOpsBench

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/ibm-foundation/AssetOpsBench, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/ibm-foundation-assetopsbench

## Pinned environment

- Project commit: `b63a5bc2bd426aedfb0b5e2fd8da6dd0327b2108`
- Test commit: `b63a5bc2bd426aedfb0b5e2fd8da6dd0327b2108`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 12.5 to 25.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 1 | 25.9 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/07450912-7d56-4def-b649-35ddc54549ce) |
| 2 | pass | 100 | 1.5 | 12.5 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/efb0b6f0-a4d1-4998-a19d-ca1afb1c5101) |

## What was observed on a clean machine

Attempt 1:

- 10 min: `TSFM resolver _import_target rejected fake test classes (servers.tsfm.tests.fake_hf_forecaster.FakeTTMForecaster) because it only allows sktime/sklearn/pyod root packages`
- 8 min: `evaluate_static_json() missing evaluation_metadata parameter and CAR scoring logic`
- 2 min: `OTLPJsonFileExporter missing google.protobuf module`
- 2 min: `test_nested_pyod_detector_still_resolves missing pyod module`

Attempt 2:

- 0.5 min: `ModuleNotFoundError: No module named 'google.protobuf' in observability/file_exporter.py`
- 0.5 min: `ModuleNotFoundError: No module named 'pyod' in test_tsfm_resolver_security.py`
- 0.5 min: `ModuleNotFoundError: No module named 'opentelemetry.exporter' in observability/file_exporter.py`
- 8 min: `TypeError: evaluate_static_json() got an unexpected keyword argument 'evaluation_metadata' in CAR scoring tests`
- 5 min: `ValueError: estimator target must be a public sktime, sklearn, or pyod class in fine-tune lifecycle tests`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
