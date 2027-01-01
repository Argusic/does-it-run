# innodb-java-reader

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/alibaba/innodb-java-reader, licensed Apache-2.0, written in Java.

Evidence and recordings: https://argusic.com/subject/innodb-java-reader

## Pinned environment

- Project commit: `9866b27eefdc61ed6f3282a68ce1948d462d6751`
- Test commit: `9866b27eefdc61ed6f3282a68ce1948d462d6751`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 3.9 to 5.7 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 6 | 5.7 | 3 | 3 | standard | not yet reviewed | [run](https://argusic.com/run/ed850660-b358-4042-ae7d-91315ba01fc8) |
| 2 | pass | 100 | 4 | 3.9 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/5832fc96-c4a3-40dd-8491-184d29aaed06) |

## What was observed on a clean machine

Attempt 1:

- 0.5 min: `PMD violation: HashMap initialization without capacity in TableDefUtil.java`
- 0.5 min: `Java compilation error: 'bool' is not a valid type in InnodbReaderBootstrapTest.java`
- 0.5 min: `Java compilation error: void cannot be converted to boolean in InnodbReaderBootstrapTest.java`

Attempt 2:

- 0.3 min: `PMD violation in TableDefUtil.java: CollectionInitShouldAssignCapacityRule (HashMap without initial capacity)`
- 0.2 min: `Compilation error: bool is not a Java keyword in InnodbReaderBootstrapTest.java line 272`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
