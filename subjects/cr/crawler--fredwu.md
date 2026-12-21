# crawler

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/fredwu/crawler, licensed MIT, written in Elixir.

Evidence and recordings: https://argusic.com/run/57b842b3-e8fc-4f07-a7ad-6c4188623c93

## Pinned environment

- Project commit: `85a2432e6a26ab42eb4c6943d0dd8f2f40290fa1`
- Test commit: `85a2432e6a26ab42eb4c6943d0dd8f2f40290fa1`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 52.6 to 59.2 minutes
- Methodology: version 1.6, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 10 | 59.2 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/57b842b3-e8fc-4f07-a7ad-6c4188623c93) |
| 2 | pass | 100 | 44 | 52.6 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/4da2c4e2-a2ef-4429-b22c-d0c2c1c46597) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `No Elixir/Erlang toolchain in container`
- 30 min: `File.mkdir_p creates directories with mode 0775 (umask 0002), but Crawler export Policy.isolated requires no group/other write on ancestry`
- 10 min: `ExUnit :tmp_dir tag creates intermediate dirs under project-root tmp/ with mode 0775`
- 5 min: `StoreTest and standalone_atomic_test use File.mkdir_p! directly without fixing permissions`

Attempt 2:

- 3 min: `No Erlang/OTP or Elixir installed in container`
- 1 min: `Elixir binaries lacked execute permission after unzip`
- 30 min: `301 test failures due to :unsafe_root - system umask 0002 created directories with mode 0775, but Crawler.Export.Filesystem.Policy.isolated/3 requires ancestors without group/other write bits`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
