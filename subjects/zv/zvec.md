# zvec

**Verdict: runs.** Argusic Score 95 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/alibaba/zvec, licensed Apache-2.0, written in C++.

Evidence and recordings: https://argusic.com/subject/zvec

## Pinned environment

- Project commit: `53c1bb60a0e560272db45eb53a4a596cbdecb2b8`
- Test commit: `53c1bb60a0e560272db45eb53a4a596cbdecb2b8`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 3; wall time 29.8 to 87 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 49.6 | 57.5 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/1b8788a6-0cbb-4ff5-bd9c-c9f2959186b3) |
| 2 | pass | 90 | 0.1 | 29.8 | 4 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/6af4e193-70e7-47f3-912c-4ca90911d588) |
| 3 | timeout | none | n/a | 87 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/7bbe01b7-f952-4b21-95e4-322512dfb47b) |

## What was observed on a clean machine

Attempt 1:

- 2.5 min: `python3.12-dev headers not installed - CMake/pybind11 FindPythonLibsNew resolves INCLUDEPY to /usr/include/python3.12 which doesn't exist`
- 5.8 min: `pybind11::module INTERFACE_INCLUDE_DIRECTORIES hard-codes /usr/include/python3.12 from sysconfig; system cmake 3.28 vs pip cmake 3.31 behaves differently`
- 2.7 min: `Python.h includes <x86_64-linux-gnu/python3.12/pyconfig.h> which was not present`
- 7.3 min: `Parallel build of _zvec.so fails because static lib targets (core_knn_flat_static, etc.) are not built before linking`
- 0.5 min: `Pip-installed Python wrapper layer v0.7.0 mismatched freshly-built _zvec.so API (tuple vs _Doc objects)`

Attempt 2:

- 25 min: `Source build from repo fails: missing python3-dev headers (/usr/include/python3.12 not found). Config error: imported target pybind11::module includes non-existent path.`
- 15 min: `Source build: submodule checkout failed for 5 submodules (RaBitQ-Library, antlr4, arrow, glog, sparsehash) because stub directories existed but were empty. Resolved by deleting stubs and re-running git submodule update.`
- 20 min: `C++ library builds fine from source. Python wheel build via scikit-build-core fails due to missing python3.12-dev system package (no root permissions to install it).`
- 10 min: `Prebuilt wheel v0.8.0 has minor API mismatch with git HEAD tests: 1 test_vamana test fails (two_pass_build default changed), 1 test_jieba test errors (get_default_jieba_dict_dir not in v0.8.0), 1 test_db_config subprocess fails without pyte`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
