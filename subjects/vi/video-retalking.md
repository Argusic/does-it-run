# video-retalking

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/OpenTalker/video-retalking, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/video-retalking

## Pinned environment

- Project commit: `893913816d1db415ccf33293368fc6f213408f4b`
- Test commit: `893913816d1db415ccf33293368fc6f213408f4b`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 7.5 to 23.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 12 | 7.5 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/3606df44-a0b9-4421-90d4-7691a795e8ad) |
| 2 | pass | 100 | 12 | 12.2 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/6d942f00-4b5c-41b1-be78-c5144664fd67) |
| 3 | pass | 100 | 24 | 23.1 | 3 | 3 | standard | reviewed on 2026-12-26 | [run](https://argusic.com/run/cf67cd7a-e97a-4896-b616-0540f2bbc6f1) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `dlib build failed due to OOM from excessive parallel compilation jobs`

Attempt 2:

- 7 min: `dlib build failed with OOM on first attempt (parallelism too high for container memory)`

Attempt 3:

- 8 min: `dlib build failed on first attempt with OOM (cc1plus killed, -j377)`
- 1 min: `uv install command failed because pip not found in the venv (uv set up venv without pip)`
- 2 min: `setup-py311.sh failed at 'uv pip install -p ... -r requirements-py311.txt' because the temp dir with the built basicsr wheel was cleaned up after the uv build step`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
