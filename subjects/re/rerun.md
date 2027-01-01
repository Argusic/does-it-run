# rerun

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/rerun-io/rerun, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/rerun

## Pinned environment

- Project commit: `12a59fc11a0ff956cd6ad7efdf8387f723298e31`
- Test commit: `12a59fc11a0ff956cd6ad7efdf8387f723298e31`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: no run possible, real run
- Valid runs: 3; wall time 19.5 to 87 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | timeout | none | n/a | 87 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/a309ffa0-43d8-4cbb-8942-24e35f472e61) |
| 2 | pass | 100 | 3 | 19.5 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/99edc569-fea2-4e3b-9745-bed0d3edf174) |
| 3 | pass | 100 | 45 | 84.6 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/a08472de-989a-4b8a-88d9-4bf7c3a91273) |

## What was observed on a clean machine

Attempt 2:

- `Native viewer requires GPU with R32Float texture support; software rasterizer (llvmpipe) in container lacks this`

Attempt 3:

- `git-lfs pointers not resolved: test resource .rrd files are 130-byte LFS pointers, causing test_server.py (1 test) and test_urdf_tree.py (16 tests) to fail`
- `Future Rust incompatibility in binrw v0.15.1 crate (warning only)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
