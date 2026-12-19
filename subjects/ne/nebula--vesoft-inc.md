# nebula

**Verdict: runs.** Argusic Score 73.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/vesoft-inc/nebula, licensed Apache-2.0, written in C++.

Evidence and recordings: https://argusic.com/run/29121fb2-4c9d-4880-98b6-3fda49b4b94f

## Pinned environment

- Project commit: `426266b5c3df856d27f747b55b916dec542b7b59`
- Test commit: `426266b5c3df856d27f747b55b916dec542b7b59`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 3; wall time 8.6 to 64.5 minutes
- Methodology: version 1.6, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fail | 20 | n/a | 8.8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/29121fb2-4c9d-4880-98b6-3fda49b4b94f) |
| 2 | pass | 100 | 3.5 | 8.6 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/a8a51b10-ac79-4f57-a053-f628e79cc2f1) |
| 3 | pass | 100 | 62 | 64.5 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/9a7086c5-6505-46d0-82d2-109b090a14ff) |

## What was observed on a clean machine

Attempt 3:

- 8 min: `oss-cdn.nebula-graph.com.cn returned 403 'denied by http_custom' when downloading the prebuilt third-party package`
- 5 min: `m4 binary missing; the bundled bison requires it`
- 3 min: `bison could not open /opt/vesoft/third-party/3.3/share/bison/m4sugar/m4sugar.m4 (hardcoded prefix)`
- 3 min: `bison reported 'm4 subprocess failed: No such file or directory' during parser generation`
- 3 min: `GCC 13 treated std::hardware_destructive_interference_size as an error under -Werror (interference-size)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
