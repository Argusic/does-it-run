# Fast-Android-Networking

**Verdict: runs.** Argusic Score 86.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/amitshekhariitbhu/Fast-Android-Networking, licensed Apache-2.0, written in Java.

Evidence and recordings: https://argusic.com/subject/fast-android-networking

## Pinned environment

- Project commit: `508e7c5b4338591b2f42bb6e526cfd3f0b8f8ed7`
- Test commit: `508e7c5b4338591b2f42bb6e526cfd3f0b8f8ed7`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 3; wall time 3 to 23.9 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 23 | 23.9 | 4 | 4 | standard | not yet reviewed | [run](https://argusic.com/run/4a6b0d59-f946-4e81-93c8-6571f3d8eaf3) |
| 2 | fail | 80 | 15 | 7 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/e3ca2c5f-fcba-4d59-97c1-50fa69d9c85a) |
| 3 | fail | 80 | 11 | 3 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/d90c16e4-30f0-4f8f-84f7-a41a870c1a5a) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `No JDK available in container`
- 3 min: `No Android SDK available`
- 5 min: `No KVM hardware acceleration available`
- `ARM system images not supported by QEMU2 emulator`

Attempt 2:

- 2 min: `Java not installed`
- `unzip not installed and cannot install system packages (no root)`
- 5 min: `Android SDK not installed`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
