# Monza

**Verdict: runs.** Argusic Score 85 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/NetX-lab/Monza, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/monza

## Pinned environment

- Project commit: `b948f1adc5829381d3657390b97bc22058c2b9b0`
- Test commit: `b948f1adc5829381d3657390b97bc22058c2b9b0`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 12.4 to 14.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 80 | 11 | 12.4 | 1 | 0 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/ab854da8-59ba-422a-9603-79cb63fb2d4c) |
| 2 | pass | 90 | 14 | 14.1 | 2 | 1 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/58bc7f71-52bd-4baa-a2e9-7391ba6860e4) |

## What was observed on a clean machine

Attempt 1:

- `test_vllm_version_compat.py collection error: ValueError: 'aimv2' is already used by a Transformers config`

Attempt 2:

- 3 min: `test_vllm_version_compat.py has 3 failures: test_real_flash_attention_backend_shape_probe_and_cuda_registration needs CUDA GPUs, test_server_builds_private_routes_and_reports_publication_status fails because vLLM cannot infer device type wi`
- 3 min: `test_vllm_version_compat.py failed collection due to transformers 4.57.6 vs vllm 0.9.2 incompatibility (aimv2 config already registered)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
