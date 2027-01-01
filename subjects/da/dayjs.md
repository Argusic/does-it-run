# dayjs

**Verdict: runs.** Argusic Score 96.7 of 100 (the mean of the recorded run scores; a timeout is not scored).

Project: https://github.com/iamkun/dayjs, licensed MIT, written in JavaScript.

Evidence and recordings: https://argusic.com/subject/dayjs

## Pinned environment

- Project commit: `d3e43be0489ff1d010aca42b3115b6059215ed60`
- Test commit: `d3e43be0489ff1d010aca42b3115b6059215ed60`
- Worker image digest: `sha256:cdd920bce7839e4d5ee566bccfa91f8cd7e91a1ae507c6cbe94dffde7808dd1c`
- Worker type: cpu
- Test depth: real run
- Valid runs: 3; wall time 20.1 to 54.6 minutes
- Methodology: version 1.10, https://argusic.com/methodology

## Runs

| Attempt | Status | Score | Install (min) | Wall (min) | Errors observed | Errors resolved | Agent | Review | Run page |
|---|---|---|---|---|---|---|---|---|---|
| 1 | pass | 100 | 0.5 | 27.4 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/15d49adf-0f47-45eb-be47-6441fc526e7c) |
| 2 | pass | 90 | 0.5 | 54.6 | 2 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/d305816a-f1e4-4428-92b2-155af31eb98b) |
| 3 | pass | 100 | 0.4 | 20.1 | 1 | 1 | standard | not yet reviewed | [run](https://argusic.com/run/745f397d-2f21-40b1-bb44-d6a108056eb3) |

## What was observed on a clean machine

Attempt 1:

- 8 min: `DST fall-back overlap test failed: dayjs.tz('2012-11-04 01:00', 'America/New_York') resolved to EST (-05:00) instead of EDT (-04:00). Root cause: in d.tz(), 'previousOffset' was computed as 'tzOffset(+d(), timezone)' using the current syste`

Attempt 2:

- 6 min: `DST fall-back overlap bug in fixOffset: guessed offset matched while another offset also maps to same local time`
- `Full build (all locales + plugins with terser) OOM-killed in container`

Attempt 3:

- 8 min: `DST fall-back overlap test in test/plugin/timezone.test.js failed - Day.js picked EST (-05:00) instead of EDT (-04:00) for ambiguous 2012-11-04 01:00 America/New_York time`

These are observations of what the environment printed, not a statement about the project's quality. Full logs and the terminal recording of each run are on the run pages above.
