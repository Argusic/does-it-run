# erupt

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/erupts/erupt, licensed Apache-2.0, written in Java.

Evidence and recordings: https://argusic.com/subject/erupt

## Pinned environment

- Project commit: `0e83df6e42dab8b64f19e1670d9b470d252187ab`
- Test commit: `0e83df6e42dab8b64f19e1670d9b470d252187ab`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 7.8 to 25.4 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 15 | 25.4 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/9f75d07a-9f8a-49e7-8689-88aa9ec419d0) |
| 2 | pass | 100 | 6 | 7.8 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/037aa7f6-2291-4df2-82d5-5bb886816719) |
| 3 | pass | 100 | 7 | 19.5 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/bcaa2faa-3414-4a29-801b-cdcdef69e043) |

## What was observed on a clean machine

Attempt 1:

- 2 min: `Java cacerts keystore was in PKCS12 format but JVM TLS layer requires JKS format`
- 1 min: `spring-boot-maven-plugin was commented out in erupt-sample/pom.xml, blocking mvn spring-boot:run`

Attempt 2:

- 2 min: `Java 17 JDK and Maven not pre-installed in the container`
- 1 min: `spring-boot:run fails because spring-boot-maven-plugin is commented out in erupt-sample/pom.xml`
- `Login returns 500 'Last unit does not have enough valid bits' with raw password`

Attempt 3:

- 5 min: `Java 17 and Maven not pre-installed in container`
- 2 min: `spring-boot-maven-plugin commented out in erupt-sample/pom.xml`
- 1 min: `Login fails with 'Last unit does not have enough valid bits' because pwdTransferEncrypt is true by default`
- 3 min: `Userinfo endpoint returns 401 Unauthorized despite valid token`
- 5 min: `App process dies silently after handling ~3-4 requests (no error in logs)`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
