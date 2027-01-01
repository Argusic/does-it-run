# geo-sleuth

**Verdict: runs.** Argusic Score 95.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Oldcircle/geo-sleuth, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/geo-sleuth

## Pinned environment

- Project commit: `e753bb3aad19b7ffd0d31ec52f921867df73eced`
- Test commit: `e753bb3aad19b7ffd0d31ec52f921867df73eced`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 3; wall time 7 to 23.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 95 | 6 | 23.2 | 4 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/62036df1-4337-4fa0-9350-6bd7bd8673c4) |
| 2 | pass | 100 | 2 | 8 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/9787e0b9-2784-48d9-95c1-031ed6fb9ee8) |
| 3 | pass with mocks | 92 | 7 | 7 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/67d6e34f-60df-44f4-9885-6d751d3a58e3) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `uv not installed; scripts require uv run`
- 3 min: `sun.py compass crashed on single-value --hfov 65 (ValueError: not enough values to unpack)`
- 2 min: `sat_scan.py grid crashed on a 0-cell bbox (ValueError: need at least one array to concatenate)`
- 3 min: `gazetteer.py info/children and osm.py need OSM Overpass, unreachable from this container's egress (Apache error page retried 3x)`

Attempt 2:

- 1 min: `uv not pre-installed`
- 1 min: `Playwright Chromium not pre-installed for revimg.py`

Attempt 3:

- 1 min: `uv not pre-installed; installed via curl`
- `ONNX Runtime pthread_setaffinity_np warnings during OCR (non-fatal affinity errors)`
- `OSM Overpass API server-side error (open64: No such file or directory) during geom query`
- 1 min: `No browser/Chrome installed for reverse image search reverse image search`
- `No GPU available; all ML runs on CPU`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
