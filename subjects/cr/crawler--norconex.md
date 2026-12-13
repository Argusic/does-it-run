# crawler

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/Norconex/crawler, licensed Apache-2.0, written in Java.

Evidence and recordings: https://argusic.com/run/87ff63f8-375d-4443-9773-3d64d630fc46

## Pinned environment

- Project commit: `f71ef79931bad4945d7da98cabf27ed5731cc7bf`
- Test commit: `f71ef79931bad4945d7da98cabf27ed5731cc7bf`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 25.8 to 28.8 minutes
- Methodology: version 1.6, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 3 | 25.8 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/87ff63f8-375d-4443-9773-3d64d630fc46) |
| 2 | pass | 100 | 29 | 28.8 | 5 | 5 | standard | not yet reviewed | [run](https://argusic.com/run/7384c966-3744-4672-b511-0ec337ab4d4e) |

## What was observed on a clean machine

Attempt 2:

- 3 min: `Java and Maven not preinstalled in the container`
- 1 min: `Maven '--help' not recognized, only '-help' accepted`
- 2 min: `Offline mode (-o) failed because local repository was empty`
- 1 min: `mvn install failed due to GPG signing plugin`
- 4 min: `SNAPSHOT dependencies not found when running exec:java on single module`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
