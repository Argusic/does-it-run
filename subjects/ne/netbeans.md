# netbeans

**Verdict: runs.** Argusic Score 93.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/apache/netbeans, licensed Apache-2.0, written in Java.

Evidence and recordings: https://argusic.com/subject/netbeans

## Pinned environment

- Project commit: `4d2a85c0e27052ba3f66a868748b7e93859a6fb6`
- Test commit: `4d2a85c0e27052ba3f66a868748b7e93859a6fb6`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, no run possible
- Valid runs: 3; wall time 29.2 to 38.1 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 27 | 30.8 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/477a7c2b-634f-4e56-ac2a-60485d8a7517) |
| 2 | fail | 80 | 37 | 38.1 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/13d9c32f-b6ef-4ca2-bb8c-362997221992) |
| 3 | pass | 100 | 28 | 29.2 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/80030498-02d8-47a2-8939-09f7d011b81b) |

## What was observed on a clean machine

Attempt 1:

- 1 min: `JDK 21+ not installed in container`
- 1 min: `Apache Ant not installed in container`

Attempt 2:

- 5 min: `JDK 21 and Apache Ant not found in container; had to download and install both from Adoptium/Temurin and Apache mirrors (no root access for apt)`
- 1 min: `First JDK download (143MB) was truncated; tar extraction failed with 'unexpected end of file'`
- 15 min: `Full test suite (test-platform, commit-validation, all-nozip, test-basic) all timed out producing no visible output after 5+ minutes each; test harness uses 'subant' which runs jUnit tests inside the full IDE, each module one at a time, tak`

Attempt 3:

- 5 min: `No JDK or Ant pre-installed in container`
- 1 min: `Initial Ant download URL 404 for version 1.10.15 - version not on server`
- 1 min: `Download of sshd-osgi-2.19.0.jar initially failed from netbeans.osuosl.org binary mirror`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
