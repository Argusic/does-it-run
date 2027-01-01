# shopping-cart

**Verdict: runs.** Argusic Score 96 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/shashirajraja/shopping-cart, licensed Apache-2.0, written in Java.

Evidence and recordings: https://argusic.com/subject/shopping-cart

## Pinned environment

- Project commit: `30fcead06d85c04a93b277d696b9efaa279673b7`
- Test commit: `30fcead06d85c04a93b277d696b9efaa279673b7`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: run with mocked services, real run
- Valid runs: 2; wall time 10.1 to 16 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass with mocks | 92 | 8 | 10.1 | 6 | 6 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/3e064399-1ec2-4f09-82fc-38f62cf0586b) |
| 2 | pass | 100 | 16 | 16 | 4 | 4 | standard | reviewed on 2026-12-23 | [run](https://argusic.com/run/d4d1403d-675b-41c3-86d6-9a8685bbc831) |

## What was observed on a clean machine

Attempt 1:

- 5 min: `No JDK or Maven installed in container`
- 1 min: `No MySQL database available`
- 1 min: `H2 SQL reserved keyword 'user' caused syntax errors`
- 0.5 min: `Queries referenced schema prefix 'shopping-cart'.product which doesn't exist in H2`
- 0.5 min: `Search was case-sensitive (H2 LIKE != MySQL LIKE behavior)`
- 0.5 min: `Add to cart did not insert new cart items, only updated existing ones`

Attempt 2:

- 8 min: `No Java, Maven, MySQL, or Tomcat pre-installed in container`
- 5 min: `MySQL binary requires libaio.so.1 which is not available without root`
- 1 min: `H2 JDBC driver not auto-registered in Tomcat classloader`
- 1 min: `H2 MySQL mode treats 'user' as reserved keyword`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
