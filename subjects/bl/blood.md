# blood

**Verdict: runs.** Argusic Score 97.8 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/anomalyco/blood, licensed MIT, written in C.

Evidence and recordings: https://argusic.com/subject/blood

## Pinned environment

- Project commit: `b6e56c64e430034f16513dd6b3137fb3089f6272`
- Test commit: `b6e56c64e430034f16513dd6b3137fb3089f6272`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 19.2 to 39.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 93.33 | 20 | 39.2 | 3 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/9d0c1d25-4a1a-4a15-a253-96c780fa80a4) |
| 2 | pass | 100 | 19 | 19.2 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/1b39a1aa-70a8-4d0b-a467-30839b8e9435) |
| 3 | pass | 100 | 30 | 19.2 | 4 | 4 | standard | reviewed on 2026-12-25 | [run](https://argusic.com/run/88a4af80-6905-447e-b7e1-8fc97abe3952) |

## What was observed on a clean machine

Attempt 1:

- 15 min: `No clang compiler found for native test execution`
- 15 min: `IR judge tests require LLVM 23+ (emitted IR uses LLVM 23 operand-bundle form of @llvm.assume)`
- `bgrep/bfd/bsed apps fail with sealed_field_read errors (private field access from outside struct)`

Attempt 2:

- 4 min: `Clang not found on system (required for native compilation/linking)`

Attempt 3:

- 15 min: `Clang 16+ not installed on system (no root access for apt)`
- 3 min: `blood load . from workspace root was killed (OOM or timeout)`
- 5 min: `blood build blood.drive.main initially failed: clang not found`
- 5 min: `clang+llvm prebuilt binary from GitHub needed libtinfo.so.5 (not on system, no root to symlink)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
