# faiss

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/facebookresearch/faiss, licensed MIT, written in C++.

Evidence and recordings: https://argusic.com/subject/faiss

## Pinned environment

- Project commit: `c3b73aaa33a779391726ff81d922fd24ce476467`
- Test commit: `c3b73aaa33a779391726ff81d922fd24ce476467`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 1; wall time 66.6 to 66.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 8 | 66.6 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/011bd56e-c394-433c-9fa9-46b89cf8cc09) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `No BLAS/LAPACK development headers installed (only runtime libs). cmake FindBLAS could not find them.`
- 3 min: `No python3-dev headers installed. Python.h and pyconfig.h missing.`
- 2 min: `gflags library not installed. perf_tests targets failed to build.`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
