# Agently

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/AgentEra/Agently, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/agently

## Pinned environment

- Project commit: `d58239501e7d4d2e50db26b6f9ebe20b86dc83a9`
- Test commit: `d58239501e7d4d2e50db26b6f9ebe20b86dc83a9`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 15.7 to 45.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 5 | 45.4 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/dd7e9def-fd89-402c-adee-d404edea1209) |
| 2 | pass | 100 | 2 | 15.7 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/256ad96e-b530-4ab1-bc64-a6e3164e9bf2) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Missing optional dependencies: python-dotenv, beautifulsoup4, fastapi, sqlmodel, aiosqlite, fastmcp`
- 2 min: `No python binary on PATH , only python3 available, but code adapters and providers hardcoded python as argv[0]`
- `9 characterization tests fail due to baseline snapshot drift (event paths and prompt content differ across package versions)`
- `test_gvisor_direct_docker_run_emits_one_fixed_runtime_argv fails , Docker daemon not available in container and monkeypatch does not cover inspect_availability()`

Attempt 2:

- 0.5 min: `Missing python-dotenv dependency for .env file loading`
- 2 min: `PythonCodeRuntimeAdapter used 'python' as subprocess argv but only 'python3' exists on this Debian system`
- 3 min: `TrustedLocalExecutionResourceProvider used shutil.which('python') which found nothing`
- 1 min: `gVisor test didn't mock is_binary_available, Docker not available`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
