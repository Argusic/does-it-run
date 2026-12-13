# framework

**Verdict: runs.** Argusic Score 100 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/vanilophp/framework, licensed MIT, written in PHP.

Evidence and recordings: https://argusic.com/run/c42ff5fb-d1a0-45bf-a1ca-2d1fb7956df0

## Pinned environment

- Project commit: `008296b7b1adea7c42d22ba331ad2117b46f5169`
- Test commit: `008296b7b1adea7c42d22ba331ad2117b46f5169`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 2; wall time 3 to 5.2 minutes
- Methodology: version 1.6, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 20 | 5.2 | 2 | 2 | standard | not yet reviewed | [run](https://argusic.com/run/c42ff5fb-d1a0-45bf-a1ca-2d1fb7956df0) |
| 2 | pass | 100 | 2.5 | 3 | 0 | 0 | standard | not yet reviewed | [run](https://argusic.com/run/10be9722-9486-4819-bb4a-f39e784a43be) |

## What was observed on a clean machine

Attempt 1:

- 8 min: `php not installed in container`
- 3 min: `composer not installed in container`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
