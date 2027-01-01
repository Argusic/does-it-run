# Vision-Agents

**Verdict: runs.** Argusic Score 94.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/GetStream/Vision-Agents, licensed Apache-2.0, written in Go.

Evidence and recordings: https://argusic.com/subject/vision-agents

## Pinned environment

- Project commit: `902db86438aab03fb64aa7e6ea3afdcc867a3e80`
- Test commit: `902db86438aab03fb64aa7e6ea3afdcc867a3e80`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 3; wall time 19.2 to 41.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 12 | 41.9 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/dd9710f3-bd53-473a-aa0c-349300a3de1a) |
| 2 | pass with mocks | 92 | 0.32 | 19.2 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/e7eb0db5-9d8f-48cd-8483-019dcd333c25) |
| 3 | pass with mocks | 92 | 3 | 25.5 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/fd66b1ba-4e4e-4578-b695-454752c40a86) |

## What was observed on a clean machine

Attempt 1:

- 8 min: `No space left on device while extracting torch/CUDA/nvidia wheels (triton, nvidia-cublas, torch) during full uv sync --all-extras --dev`
- 2 min: `Docker daemon not available , 10 tests in test_agent_launcher.py and 16 tests in test_redis_store.py raise DockerException on collection`

Attempt 2:

- `Docker daemon not available - testcontainers RedisContainer requires Docker (used for session_registry and AgentLauncherWithStorage tests)`
- `plugins/local tests: PortAudio library not found (sounddevice import fails)`
- `test_silero_predict fails with 504 Gateway Timeout downloading silero_vad.onnx from GitHub`

Attempt 3:

- 1 min: `PortAudio library not found - plugins/local/tests collection fails`
- 1 min: `Docker not available - 34 tests in 3 files fail due to RedisContainer`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
