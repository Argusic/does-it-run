# osmnx

**Verdict: runs.** Argusic Score 70.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/gboeing/osmnx, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/osmnx

## Pinned environment

- Project commit: `74e68ce2200b23c04f6ec2a864a6c24859bbf08d`
- Test commit: `74e68ce2200b23c04f6ec2a864a6c24859bbf08d`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run, no run possible
- Valid runs: 3; wall time 10.2 to 75 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 0.25 | 75 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/1ba6b80a-f80a-457c-b898-452790a55bf2) |
| 2 | pass | 100 | 4 | 25.1 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/0cbf9bd4-c096-437e-ba88-3835f64e4197) |
| 3 | fail | 20 | n/a | 10.2 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/dd30dbd5-ce45-4403-8da3-4c59cbefd9ee) |

## What was observed on a clean machine

Attempt 1:

- 25 min: `Overpass API (overpass-api.de) unreachable from this container - all Overpass-dependent tests would hang waiting for connection`
- 8 min: `test_elevation: 'numpy.ndarray.squeeze()' on single-element raster sample reduces to a 0-d array, causing 'TypeError: iteration over a 0-d array' in '_query_raster' multiprocessing path`
- 15 min: `Mock-generated street grid data lacks 'maxspeed', 'lanes', 'highway' type diversity required by test_routing and the consolidate step in test_elevation`

Attempt 2:

- 5 min: `elevation.py:_query_raster: np.squeeze() collapses single-point arrays to 0-d, causing 'TypeError: iteration over a 0-d array'`
- 3 min: `_osm_xml.py:_save_graph_xml: calling fillna(False) on a string-typed column raises pandas Pandas4Warning/bug with newer pandas`
- 3 min: `routing.py:add_edge_speeds: hwy_speeds dict creates int64 Series then assigns float into it, deprecated in pandas 3.x`
- `test_graph_from and test_features fail: public Overpass API returns 502 Gateway Timeout (server at capacity)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
