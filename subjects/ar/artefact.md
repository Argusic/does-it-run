# Artefact

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/ArtefactApp/Artefact, licensed Apache-2.0, written in Rust.

Evidence and recordings: https://argusic.com/subject/artefact

## Pinned environment

- Project commit: `da4a92942a02f5716d566e53705bdc7a9a6b213e`
- Test commit: `da4a92942a02f5716d566e53705bdc7a9a6b213e`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 31.2 to 37.2 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 36.3 | 37.2 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/935a8ba9-10d4-4f65-8dd6-1c4006aafd7a) |
| 2 | pass | 100 | 31 | 31.2 | 0 | 0 | standard | reviewed on 2026-12-30 | [run](https://argusic.com/run/d4d4456f-f5ab-4ef8-8dcb-ee3e00bb6ab9) |

## What was observed on a clean machine

Attempt 1:

- 10 min: `Rust toolchain not installed`
- 1 min: `Android app cannot be built: no Java, Kotlin, Android SDK, NDK, or Gradle in container`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
