# gocd

**Verdict: runs.** Argusic Score 97.3 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/gocd/gocd, licensed Apache-2.0, written in Java.

Evidence and recordings: https://argusic.com/subject/gocd

## Pinned environment

- Project commit: `9a49867bc65426e55bb6ce8aa17cc2afc9862dd4`
- Test commit: `9a49867bc65426e55bb6ce8aa17cc2afc9862dd4`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run, run with mocked services
- Valid runs: 3; wall time 25.6 to 73.8 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 41 | 42 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/5eb05019-8ef9-40fa-b935-a12e0236a809) |
| 2 | pass | 100 | 73 | 73.8 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/dd6e41b5-d15a-4d94-9839-3a84c6fe817d) |
| 3 | pass with mocks | 92 | 1.5 | 25.6 | 6 | 6 | standard | not yet reviewed | [run](https://argusic.com/run/5750b160-5d3a-432f-bfe2-088bba4efda3) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `No Java JDK found in container`
- 1 min: `Gradle toolchain requires JDK 25 but auto-provisioning disabled`
- 1 min: `JRuby initializeRailsGems fails with 'Could not create JVM' due to --sun-misc-unsafe-memory-access=allow flag not supported by JDK 21`
- `SCM binary tests fail: svn, hg, p4, ant not installed (no root)`
- `JettyWorkDirValidatorTest.shouldSetJettyHomeAndBasePropertyIfItsNotSet fails - pre-existing test design issue with Mockito mock vs System.setProperty`

Attempt 2:

- 2 min: `No JDK 25 in container`
- 1 min: `AntTaskBuilderTest fails without 'ant' binary`
- 3 min: `MaterialExpansionServiceTest fails without 'svn' binary`
- 1 min: `JettyWorkDirValidatorTest.shouldSetJettyHomeAndBasePropertyIfItsNotSet fails: mock always returns empty string`
- `Rails gem cache corrupted (i18n-1.15.2.gem missing metadata). fatJAR build cannot complete`

Attempt 3:

- 1 min: `Missing JDK 25 - installed manually via Azul Zulu JDK 25`
- 0.5 min: `Missing Mercurial (hg) required by common module tests`
- `Missing Subversion (svn) - 4 test failures in common, ~70 in domain`
- `Missing Perforce (p4d) - ~50 test failures in domain module`
- `Missing Ant build tool - 1 server test failure (AntTaskBuilderTest)`
- `JettyWorkDirValidatorTest - 1 pre-existing server test failure`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
