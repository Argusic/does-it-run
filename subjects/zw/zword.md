# zword

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/sai2fast/zword, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/zword

## Pinned environment

- Project commit: `9c1c018516588125ae42fa8869b19bb490ae880b`
- Test commit: `9c1c018516588125ae42fa8869b19bb490ae880b`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 26.7 to 85.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 50 | 85.1 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/73a5a2e9-f639-4b1a-a6be-6970e95235bd) |
| 2 | pass | 100 | 18 | 26.9 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/f47698fc-00c9-4262-b2a2-7b85361eb9d3) |
| 3 | pass | 100 | 32 | 26.7 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/4ea0143b-bc70-4401-8527-3a6ebc511582) |

## What was observed on a clean machine

Attempt 1:

- 15 min: `Container umask 0002 creates group-writable temp dirs (0775) which zword security validation rejects`
- `In-crate unit test binary exceeds ~1 GB RAM and is OOM-killed`

Attempt 2:

- `ar_members_materialize_like_zip_members test: generated output directory has a writable non-sticky ancestor check fails in container's /tmp`
- `interrupted_zip_is_rejected_without_changing_saved_members test: same ancestor check failure`

Attempt 3:

- `3 integration tests failed due to Docker root / permission (0o755) triggering zword security trust check`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
