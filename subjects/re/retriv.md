# retriv

**Verdict: runs.** Argusic Score 97.5 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/AmenRa/retriv, licensed MIT, written in Python.

Evidence and recordings: https://argusic.com/subject/retriv

## Pinned environment

- Project commit: `0c418a87f06a66e89d388ea3bf52575faf287d91`
- Test commit: `0c418a87f06a66e89d388ea3bf52575faf287d91`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 11.4 to 16 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 95 | 13 | 11.4 | 4 | 3 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/5949f36d-e25a-4c68-aa22-a8ab41ec691a) |
| 2 | pass | 100 | 29 | 16 | 4 | 4 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/cf20afe5-ee95-4cce-bf81-a5891c6f6169) |

## What was observed on a clean machine

Attempt 1:

- 3 min: `krovetzstemmer: C++ extension requires Python.h (python3-dev), not installable without root`
- 2 min: `pystemmer==2.0.1: C extension requires python3-dev to compile from source`
- 1 min: `numpy version conflict: pyarrow requires numpy>=2.0 but autofaiss requires numpy<2`
- 1 min: `test_data/multifield_collection.jsonl missing from repo for advanced_retriever test_index_file`

Attempt 2:

- 5 min: `krovetzstemmer: C extension requires Python.h (python3.12-dev) which is not installed and cannot be installed without root`
- 5 min: `pystemmer==2.0.1: C extension requires Python.h (python3.12-dev) which is not installed and cannot be installed without root`
- 2 min: `numpy 1.26.4 is incompatible with pyarrow (dependency of embedding_reader/autofaiss)`
- 1 min: `tests/test_data/multifield_collection.jsonl is missing (not in git repo)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
