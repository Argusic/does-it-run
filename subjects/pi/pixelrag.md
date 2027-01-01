# PixelRAG

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/StarTrail-org/PixelRAG, licensed Apache-2.0, written in Python.

Evidence and recordings: https://argusic.com/subject/pixelrag

## Pinned environment

- Project commit: `aba824b3172c58e7c76f5ee61a06dcec18c1c7cf`
- Test commit: `aba824b3172c58e7c76f5ee61a06dcec18c1c7cf`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 4 to 12.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 1 | 4 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/2bcaeee0-09fe-4d03-92e6-70aef273ffa3) |
| 2 | pass | 100 | 30 | 6.5 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/8d20077e-1a82-4fb1-9921-c578cd3ff88f) |
| 3 | pass | 100 | 12 | 12.1 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/feedd270-b68d-45b0-a180-56b1230dca82) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `Missing pytest - dev extra not installed`
- 1 min: `Missing zstandard - Chrome headless_shell extraction fails`

Attempt 2:

- 3 min: `uv not installed; project requires uv sync`
- 1 min: `pytest missing after uv sync (extras not in default sync)`
- 15 min: `Render tests failed: zstd binary/zstandard module missing, could not extract bundled 81MB headless_shell`

Attempt 3:

- 1 min: `zstandard/zstd not installed, needed to decompress headless_shell archive`
- 3 min: `Missing _department_positions and _department_search_params in serve API module, causing 5 test failures`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
