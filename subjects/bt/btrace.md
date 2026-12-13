# btrace

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/btraceio/btrace, licensed Apache-2.0, written in Java.

Evidence and recordings: https://argusic.com/subject/btrace

## Pinned environment

- Project commit: `a1b6b59c34768659116029041985b9c9546f8983`
- Test commit: `a1b6b59c34768659116029041985b9c9546f8983`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 17.5 to 33.9 minutes
- Methodology: version 1.6, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 4.5 | 33.9 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/45ea682d-6da9-4aac-b3e2-77aeced750aa) |
| 2 | pass | 100 | 20 | 17.5 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/73fa8529-381e-4dd2-b243-821310d6e4ea) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `No Java JDK installed in container; needed JDK 8, 11, 21, 24 for multi-toolchain build`
- 2.5 min: `Issue884PublishedFatAgentE2ETest failed because forked Gradle processes didn't inherit toolchain config`

Attempt 2:

- 5 min: `No Java runtime available in container`
- 10 min: `Gradle toolchain auto-detection cannot find manually installed JDKs`
- 5 min: `JDK 24 required for btrace-agent java24 source set compilation`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
